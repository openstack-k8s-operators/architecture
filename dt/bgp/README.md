# BGP Deployed Topologies - shared kustomize components

If you are looking for information on how to deploy a BGP DT, see the README of
the DT in the examples directory:
[bgp_dt01](../../examples/dt/bgp_dt01/README.md),
[bgp_dt04_ipv6](../../examples/dt/bgp_dt04_ipv6/README.md),
[bgp_dt05](../../examples/dt/bgp_dt05/README.md),
[bgp-l3-xl](../../examples/dt/bgp-l3-xl/README.md) and
[dz-storage](../../examples/dt/dz-storage/README.md).
bgp_dt02 is a variant of bgp_dt01 with eBGP on racks r1 and r2.

This directory holds the kustomize logic (Components with patches,
replacements and CR skeletons) shared by all those DTs. Their values (the
`*values.yaml` ConfigMaps you are expected to edit) live in
`examples/dt/<dt>/`; the kustomizations there only list the Components below
and their values.

## Components

### Control plane

| Component | Content |
|---|---|
| [`dt/bgp`](kustomization.yaml) | OpenStackControlPlane for BGP: heat, ovnNorthd on internalapi, no ovnController on the OCP nodes, glance/swift, octavia and neutron settings from `service-values`. |
| [`control-plane/octavia-nodeselector`](control-plane/octavia-nodeselector/kustomization.yaml) | Octavia `nodeSelector`. |
| [`control-plane/octavia-lb-mgmt-network`](control-plane/octavia-lb-mgmt-network/kustomization.yaml) | Octavia `lbMgmtNetwork` (VLAN provider network through the networkers). |
| [`control-plane/designate`](control-plane/designate/kustomization.yaml) | Designate and its redis instance. |

### Networking (MetalLB, NetworkAttachmentDefinitions, NetConfig)

| Component | Content |
|---|---|
| [`networking`](networking/kustomization.yaml) | MetalLB BGP advertisement and address pools (L2Advertisements and the tenant pool removed), NADs, NetConfig. |
| [`networking/ocp-3w1t`](networking/ocp-3w1t/kustomization.yaml) | BGPPeers and tester BGP NAD for 3 OCP workers (2 BGP peers each) and 1 tester (1 BGP peer), IPv4. |
| [`networking/ocp-3w1t-peer-asn`](networking/ocp-3w1t-peer-asn/kustomization.yaml) | Per-node `peerASN` for the `ocp-3w1t` BGPPeers. |
| [`networking/ocp-3w1t-ipv6`](networking/ocp-3w1t-ipv6/kustomization.yaml) | Dual-stack variant of `ocp-3w1t`, plus the IPv4 BGP networks in NetConfig. |
| [`networking/ocp-9w1t`](networking/ocp-9w1t/kustomization.yaml) | Same as `ocp-3w1t` for 9 OCP workers and 1 tester. |

### NodeNetworkConfigurationPolicies (OCP workers)

| Component | Content |
|---|---|
| [`nncp/ocp-3w1t`](nncp/ocp-3w1t/kustomization.yaml) | NNCPs of 3 OCP workers (2 BGP interfaces each) and 1 tester (1 BGP interface): BGP and loopback interfaces, IPv4. |
| [`nncp/ocp-3w1t-ipv6`](nncp/ocp-3w1t-ipv6/kustomization.yaml) | Dual-stack variant of `nncp/ocp-3w1t`. |
| [`nncp/ocp-9w1t`](nncp/ocp-9w1t/kustomization.yaml) | Same as `nncp/ocp-3w1t` for 9 OCP workers and 1 tester. |
| [`nncp/octavia-bridge`](nncp/octavia-bridge/kustomization.yaml) | Octavia interface as a linux bridge on every worker. |
| [`nncp/octavia-vlan`](nncp/octavia-vlan/kustomization.yaml) | Octavia interface as a VLAN host interface on workers 0-2 (not the tester). |
| [`nncp/designate`](nncp/designate/kustomization.yaml) | Designate interface as a linux bridge on every worker. |

### Data plane

| Component | Content |
|---|---|
| [`edpm/nodeset`](edpm/nodeset/kustomization.yaml) | OpenStackDataPlaneNodeSet built from the rack's `edpm-nodeset-values`, plus the `bgp-route-metric` service. |
| [`edpm/deployment`](edpm/deployment/kustomization.yaml) | OpenStackDataPlaneDeployment. |

## Which DT uses what

| DT | NNCP | Networking | Control plane |
|---|---|---|---|
| bgp_dt01 | `ocp-3w1t`, `octavia-bridge`, `designate` | `networking`, `ocp-3w1t` | `dt/bgp`, `octavia-nodeselector`, `designate` |
| bgp_dt02 | `ocp-3w1t`, `octavia-bridge`, `designate` | `networking`, `ocp-3w1t`, `ocp-3w1t-peer-asn` | `dt/bgp`, `octavia-nodeselector`, `designate` |
| bgp_dt04_ipv6 | `ocp-3w1t-ipv6` | `networking`, `ocp-3w1t-ipv6` | `dt/bgp` |
| bgp_dt05 | `ocp-3w1t`, `octavia-vlan`, `designate` | `networking`, `ocp-3w1t` (+ ASN 65000 patch) | `dt/bgp`, `octavia-nodeselector`, `octavia-lb-mgmt-network`, `designate` |
| bgp-l3-xl | `ocp-9w1t` (+ tester prefix-length replacement) | `networking`, `ocp-9w1t` | `dt/bgp` |
| dz-storage | `ocp-9w1t` | `networking`, `ocp-9w1t` | `dt/bgp` (+ its own storage and availability zone settings) |

Every data plane nodeset uses `edpm/nodeset` and the deployment uses
`edpm/deployment`.

## Rules when composing Components

- Kustomize applies Components in the order they are listed. List them as in
  the table above:
  - NNCP: the topology Component first. Its replacements rename the NNCPs from
    `node-N` to `worker-M`, and the feature Components (`octavia-*`,
    `designate`) target the renamed NNCPs. List `octavia-*` before `designate`
    so the interfaces keep their order.
  - Networking: `networking` first, then the topology Component, then
    `ocp-3w1t-peer-asn` if needed.
  - Control plane: `dt/bgp` first, then the feature Components.
- A DT-specific difference that no other DT shares goes in the DT's own
  kustomization, after the Components (see bgp_dt05 networking or bgp-l3-xl
  NNCP).
- These Components read the values ConfigMaps of the DT through
  replacements, so they cannot be built on their own. Build the examples
  kustomizations that use them instead (`./test-kustomizations.sh examples/`).

## EDPM nodeset values

The EDPM values are not in this directory: like every other value, they live
in each DT under `examples/dt/<dt>/edpm/`, layered so that nothing is repeated
per rack:

```
examples/dt/<dt>/edpm/
  common/compute/        # values shared by every rack
  common/networker/      # what the networker racks change on top of compute
  common/<feature>/      # optional, values shared by some racks only
                         # (e.g. bgp_dt02 ebgp, bgp_dt04_ipv6 network-config-rN)
  computes/rN/values/    # rack inventory, merged last
  networkers/rN/values/
```

- The rack values are merged in a child kustomization (`rN/values/`), so the
  `edpm-nodeset-values` ConfigMap is complete before `edpm/nodeset` reads it
  through replacements.
- Keep `nodes` in the rack values only: CI replaces the nodes of every rack
  and would merge them with nodes defined in a shared file.
- Keep the `config.kubernetes.io/local-config: "true"` annotation in every
  values file: CI uses it to find the ConfigMap to update.
- The automation stages point to `values/values.yaml` as `src_file`, and list
  `examples/dt/<dt>/edpm/common` and `dt/bgp` in `trigger_files`, because no
  stage path covers them.

## Adding a new BGP DT

1. Pick the topology Components that match the OCP cluster (or add a new
   topology Component), plus the feature Components the DT needs.
2. Write the DT's values under `examples/dt/<dt>/`: `service-values.yaml`,
   `control-plane/networking/nncp/values.yaml` and the EDPM values described
   above.
3. Add the thin kustomizations listing the Components and the values, and the
   automation stages under `automation/vars/<dt>.yaml`, with `dt/bgp` and
   `examples/dt/<dt>/edpm/common` in `trigger_files`.
