# Configuring and deploying the dataplane - networker and compute nodes

## Assumptions

- The [control plane](control-plane.md) has been created and successfully deployed
- An infrastructure of spine/leaf routers exists, is properly connected to the
  pre-provisioned EDPM nodes. Leaf routers use ASN **65000** (iBGP with EDPM);
  spines and router-0 use ASN **64999** with eBGP on spine↔leaf links
  (see [README](README.md)).

## Initialize

Switch to the "openstack" namespace
```
oc project openstack
```
Change to the bgp_dt05/ directory
```
cd architecture/examples/dt/bgp_dt05/
```
The EDPM nodeset values are layered, and each rack's nodeset is built from
the merge of:

1. [edpm/common/compute/values.yaml](edpm/common/compute/values.yaml): values
   shared by every rack (SSH keys, ansible variables including the EVPN
   settings, network configuration template, networks and compute services).
2. [edpm/common/networker/values.yaml](edpm/common/networker/values.yaml)
   (networker racks only): what networkers change on top of the compute
   values, i.e. the Octavia management network bridge and its bridge mapping.
3. `edpm/{computes,networkers}/rN/values/values.yaml`: rack-specific values,
   i.e. the node inventory. These take precedence over the shared values.

Edit the shared values to suit your environment:

```
vi edpm/common/compute/values.yaml
vi edpm/common/networker/values.yaml
```

Edit the networker values.yaml files corresponding to each rack (r0, r1 and r2)
to suit your environment:

- [edpm/networkers/r0/values/values.yaml](edpm/networkers/r0/values/values.yaml)
- [edpm/networkers/r1/values/values.yaml](edpm/networkers/r1/values/values.yaml)
- [edpm/networkers/r2/values/values.yaml](edpm/networkers/r2/values/values.yaml)

```
vi edpm/networkers/r0/values/values.yaml
```

Edit the compute values.yaml files corresponding to each rack (r0, r1 and r2)
to suit your environment:

- [edpm/computes/r0/values/values.yaml](edpm/computes/r0/values/values.yaml)
- [edpm/computes/r1/values/values.yaml](edpm/computes/r1/values/values.yaml)
- [edpm/computes/r2/values/values.yaml](edpm/computes/r2/values/values.yaml)

```
vi edpm/computes/r0/values/values.yaml
```

## Create Networker and Compute Nodeset CRs

Generate the networkers dataplane nodeset CRs for each rack.
```
kustomize build edpm/networkers/r0 > edpm-r0-networker-nodeset.yaml
kustomize build edpm/networkers/r1 > edpm-r1-networker-nodeset.yaml
kustomize build edpm/networkers/r2 > edpm-r2-networker-nodeset.yaml
```
Generate the computes dataplane nodeset CRs for each rack.
```
kustomize build edpm/computes/r0 > edpm-r0-compute-nodeset.yaml
kustomize build edpm/computes/r1 > edpm-r1-compute-nodeset.yaml
kustomize build edpm/computes/r2 > edpm-r2-compute-nodeset.yaml
```

## Create EDPM  Deployment CR

Generate the dataplane deployment CR.
```
kustomize build edpm/deployment > edpm-deployment.yaml
```

## Apply the Nodeset CRs

Apply the Networker nodeset CRs
```
oc apply -f edpm/networkers/r0/edpm-r0-networker-nodeset.yaml
oc apply -f edpm/networkers/r1/edpm-r1-networker-nodeset.yaml
oc apply -f edpm/networkers/r2/edpm-r2-networker-nodeset.yaml
```
Wait for Networker dataplane nodesets setup to finish
```
oc wait osdpns r0-networker-nodes --for condition=SetupReady --timeout=600s
oc wait osdpns r1-networker-nodes --for condition=SetupReady --timeout=600s
oc wait osdpns r2-networker-nodes --for condition=SetupReady --timeout=600s
```
Apply the Compute nodeset CRs
```
oc apply -f edpm/computes/r0/edpm-r0-compute-nodeset.yaml
oc apply -f edpm/computes/r1/edpm-r1-compute-nodeset.yaml
oc apply -f edpm/computes/r2/edpm-r2-compute-nodeset.yaml
```
Wait for Compute dataplane nodesets setup to finish
```
oc wait osdpns r0-compute-nodes --for condition=SetupReady --timeout=600s
oc wait osdpns r1-compute-nodes --for condition=SetupReady --timeout=600s
oc wait osdpns r2-compute-nodes --for condition=SetupReady --timeout=600s
```

## Apply the deployment

Start the deployment
```
oc apply -f edpm/deployment/edpm-deployment.yaml
```
Wait for dataplane deployment to finish
```
oc wait osdpd edpm-deployment --for condition=Ready --timeout=2400s
```
