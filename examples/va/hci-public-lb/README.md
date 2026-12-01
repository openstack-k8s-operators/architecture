# HCI with MetalLB-backed public endpoints

The [hci](../hci/README.md) VA with the public endpoints of **all deployed API
services** served by MetalLB `LoadBalancer` Services instead of OpenShift
Routes: barbican, cinder, glance, horizon, keystone, neutron, nova (with its
cell1 noVNC proxy), placement, and, once the post-Ceph stage enables them,
heat (API and CFN), manila, aodh and watcher. Everything else - control plane,
networks, data plane, Ceph - is the hci VA.

Only services whose operator sets the public vhost `ServerName` from
`endpointURL` can be converted; extend the patch in
`overlay/kustomization.yaml` as other operators gain that. The services hci
leaves disabled (designate, ironic, octavia, swift) have no public endpoint
here.

## Networks

The `nncp-configuration` and `network-configuration` stages add a dedicated
`publicapi` network:

- VLAN 24 on `enp6s0`, `172.21.0.0/24`, MTU 1496, with one address per OCP
  node (`172.21.0.5`, `.6`, `.7`).
- A MetalLB pool `172.21.0.80-172.21.0.90` and its L2 advertisement on the
  `publicapi` interface.

Only the OCP nodes are attached to this network. There is no `NetConfig`
entry, no `NetworkAttachmentDefinition` and no pod behind it: it carries the
public Services only. The EDPM nodes keep using the internal endpoints.

The values live in
[networking/nncp/values.yaml](networking/nncp/values.yaml), a copy of the hci
one with the `publicapi` entries (node addresses, VLAN, MTU, pool range).
Kustomize can only read values from inside its own root, so keep the copy in
sync with hci.

## Endpoints

All public endpoints share the VIP `172.21.0.85` of the `publicapi` pool
(`allow-shared-ip: public-endpoints`). Each service has its own front port, so
they do not collide on the shared VIP, and its own hostname under
`public.openstack.lab`:

| Service | Hostname | Port | Set in `override` |
|---|---|---|---|
| keystone | `keystone.public.openstack.lab` | 13000 | `keystone.template` |
| nova | `nova.public.openstack.lab` | 13774 | `nova.template.apiServiceTemplate` |
| nova cell1 noVNC | `novncproxy.public.openstack.lab` | 13080 | `nova.template.cellTemplates.cell1.noVNCProxyServiceTemplate` |
| neutron | `neutron.public.openstack.lab` | 13696 | `neutron.template` |
| glance | `glance.public.openstack.lab` | 13292 | `glance.template.glanceAPIs.default` |
| cinder | `cinder.public.openstack.lab` | 13776 | `cinder.template.cinderAPI` |
| barbican | `barbican.public.openstack.lab` | 13311 | `barbican.template.barbicanAPI` |
| placement | `placement.public.openstack.lab` | 13778 | `placement.template` |
| heat | `heat.public.openstack.lab` | 13004 | `heat.template.heatAPI` |
| heat-cfn | `heat-cfn.public.openstack.lab` | 13005 | `heat.template.heatCfnAPI` |
| manila | `manila.public.openstack.lab` | 13786 | `manila.template.manilaAPI` |
| aodh | `aodh.public.openstack.lab` | 13042 | `telemetry.template.autoscaling.aodh` |
| watcher | `watcher.public.openstack.lab` | 13322 | `watcher.template.apiServiceTemplate` |
| horizon | `horizon.public.openstack.lab` | 443 | `horizon.template` (single Service, no `public`/`internal` map) |

Every endpoint uses a bring-your-own certificate: one `public-byo-cert` secret
with all the hostnames above as SANs, and the CA of that certificate in
`byo-ca-bundle`, referenced by `spec.tls.caBundleSecretName`.

## Before applying the control plane

The control plane references four things that the operators do not create.
None of them is a kustomize input; create them first.

### 1. A gateway and a firewall

The `publicapi` VLAN needs a router for clients that are not on
`172.21.0.0/24`, and the front ports of the table above open in the firewall
between those clients and the VIP.

### 2. The certificate and its CA

```shell
oc create secret tls public-byo-cert -n openstack \
  --cert=public.openstack.lab.crt --key=public.openstack.lab.key
oc create secret generic byo-ca-bundle -n openstack --from-file=ca.crt=company-ca.crt
```

The certificate has to be valid for every hostname listed above (SAN, not only
CN). The secrets must exist before the control plane is applied: as long as
`public-byo-cert` is missing the control plane retries every 10 seconds and
reports `OpenStackControlPlaneCustomTLSReadyCondition=False`.

### 3. DNS records

The hostnames are **not** registered by the operators. Each one must resolve
to `172.21.0.85` in every resolver that has to answer for it:

- the upstream/corporate DNS server used by external clients,
- the upstream server of the cluster DNS, so pods (including the service pods
  that call the public endpoints) resolve them,
- the upstream server of the control plane dnsmasq, which the EDPM nodes use.
  Do not add the names to dnsmasq itself; point it at the upstream server with
  `spec.dns.template.options` (`server`) in the `OpenStackControlPlane`
  instead.

```shell
oc rsh openstackclient getent hosts keystone.public.openstack.lab
```

### 4. Return routing for clients outside the public network

MetalLB in layer 2 mode answers on the `publicapi` interface, but replies to
clients outside `172.21.0.0/24` would leave through the node's default route.
This needs OVN-Kubernetes local gateway mode (`routingViaHost: true`) and a
`NodeNetworkConfigurationPolicy` on every node that has the `publicapi`
interface. The rules match the **ClusterIP** of each public Service, so apply
it after the control plane has created them, and add a rule whenever a new
public Service appears (the post-Ceph stage enables four more):

```shell
oc get svc -n openstack \
  -o custom-columns=NAME:.metadata.name,TYPE:.spec.type,CLUSTER-IP:.spec.clusterIP,LB-IP:.status.loadBalancer.ingress[0].ip \
  | grep LoadBalancer
```

```yaml
apiVersion: nmstate.io/v1
kind: NodeNetworkConfigurationPolicy
metadata:
  name: public-endpoint-policy-routing
spec:
  nodeSelector:
    node-role.kubernetes.io/worker: ""
  desiredState:
    routes:
      config:
      - destination: 0.0.0.0/0
        next-hop-address: <publicapi gateway>
        next-hop-interface: publicapi
        table-id: 620
    route-rules:
      config:
      - ip-from: 172.30.0.0/16      # Service network: replies to the public subnet
        ip-to: 172.21.0.0/24        # stay on the connected route
        route-table: 254
        priority: 200
      - ip-from: 172.30.0.0/16      # pod to VIP traffic: handled by OVN-Kubernetes
        ip-to: 10.128.0.0/14
        route-table: 254
        priority: 201
      - ip-from: <keystone-public ClusterIP>/32   # one rule per public Service
        route-table: 620
        priority: 210
```

See [Return routing for clients outside the public
network](https://github.com/openstack-k8s-operators/dev-docs/blob/main/public_endpoint_loadbalancer.md#return-routing-for-clients-outside-the-public-network)
for the full rules and the variants (per-client-network routes, BGP instead of
layer 2). The Service and pod networks above are the OpenShift defaults; read
the values of your cluster with `oc get network.config.openshift.io cluster`.

## Stages

The stages and their order are the ones of [hci](../hci/README.md), and the
machine-readable list with the wait conditions is
[automation/vars/hci-public-lb.yaml](../../../automation/vars/hci-public-lb.yaml).

| Stage | Path | Differs from hci |
|---|---|---|
| `nncp-configuration` | `examples/va/hci-public-lb/networking/nncp` | adds the `publicapi` VLAN |
| `network-configuration` | `examples/va/hci-public-lb/networking` | adds the `publicapi` pool and advertisement |
| `control-plane` | `examples/va/hci-public-lb/control-plane` | adds the public endpoints overlay |
| `edpm-pre-ceph-nodeset` | `examples/va/hci/edpm-pre-ceph/nodeset` | no |
| `edpm-pre-ceph-deployment` | `examples/va/hci/edpm-pre-ceph/deployment` | no |
| `edpm-post-ceph-nodeset` | `examples/va/hci-public-lb/edpm-post-ceph` | adds the public endpoints overlay |
| `edpm-post-ceph-deployment` | `examples/va/hci/deployment` | no |

The `control-plane` and `edpm-post-ceph-nodeset` stages both apply the control
plane (the second one with the Ceph settings and the services hci enables
then), so they must share the same public endpoints overlay (`overlay/`):
with a plain hci apply, the second one would remove the public endpoints.
That is why the post-Ceph nodeset is built from this VA and not from
`examples/va/hci`.

```shell
cd architecture/examples/va/hci-public-lb

kustomize build networking/nncp > nncp.yaml
oc apply -f nncp.yaml
oc wait nncp -l osp/nncm-config-type=standard --for jsonpath='{.status.conditions[0].reason}'=SuccessfullyConfigured --timeout=300s

kustomize build networking > network.yaml
oc apply -f network.yaml
oc wait pod -n metallb-system -l app=metallb -l component=speaker --for condition=Ready --timeout=300s

kustomize build control-plane > control-plane.yaml
oc apply -f control-plane.yaml
oc wait osctlplane controlplane --for condition=Ready --timeout=3600s
# now apply the policy routing of section 4
```

The pre-Ceph dataplane stages are the hci ones, see [Configure and deploy the
initial data plane](../hci/dataplane-pre-ceph.md); between them, install Ceph
on the compute nodes. After that, build the post-Ceph nodeset from this VA:

```shell
cd architecture/examples/va/hci-public-lb
kustomize build edpm-post-ceph > nodeset-post-ceph.yaml
oc apply -f nodeset-post-ceph.yaml
oc wait osdpns openstack-edpm --for condition=SetupReady --timeout=600s
```

Then follow [Update the control plane and finish deploying the data
plane](../hci/dataplane-post-ceph.md) for the deployment, and refresh the
policy routing once it is done, when the public Services of heat, manila, aodh
and watcher exist.

## Verification

```shell
oc get svc keystone-public -n openstack
oc rsh openstackclient openstack endpoint list --service identity --interface public
openssl s_client -connect 172.21.0.85:13000 -servername keystone.public.openstack.lab \
  </dev/null 2>/dev/null | openssl x509 -noout -subject -ext subjectAltName -issuer
curl -sv --cacert company-ca.crt https://keystone.public.openstack.lab:13000/
oc get openstackcontrolplane -n openstack -o yaml | grep -A3 CustomTLSReady
```

## Testing with CI Framework

[CI Framework](https://github.com/openstack-k8s-operators/ci-framework) is one
way to deploy this VA; it is not needed to use the CRs. Its
`scenarios/reproducers/va-hci-public-lb.yml` scenario
(`cifmw_architecture_scenario: hci-public-lb`) adds the router VM and
regenerates `networking/nncp/values.yaml` from hci, and the automation file
runs the hooks that stand in for the prerequisites above:

- `public_endpoints_byo_cert.yml` creates `public-byo-cert` and
  `byo-ca-bundle`, reading the hostnames from the overlay located by
  `cifmw_public_endpoints_overlay` (set by the scenario to
  `overlay/kustomization.yaml`).
- `public_endpoints_dns.yml` registers the hostnames in the dnsmasq of the
  `hypervisors` inventory group, at `cifmw_public_endpoints_dns_address`; run
  it with `cifmw_public_endpoints_dns_state=absent` to remove the records.
- `public_endpoints_policy_routing.yml` applies the policy routing after the
  `control-plane` stage and again after `edpm-post-ceph-deployment`.
