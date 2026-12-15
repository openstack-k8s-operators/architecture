# RHOSO Deployed Topology - BGP DT04 - Kernel routing and OVN NB DB driver with IPv6 controlplane

This document describes the BGP Deployed Topology (DT), used to test the
BGP Dynamic Routing functionality on Red Hat OpenStack Services on OpenShift
(RHOSO) configuring its controlplane with IPv6.

The CRs included within this DT should be applied on an environment where EDPM
and OCP nodes are connected through a spine/leaf network. The BGP protocol
should be enabled on those spine and leaf routers.

## Purpose

This IPv6 BGP DT (DT04) tests the following BGP configuration:
* Neutron API configured with ovn-bgp service_plugin at controlplane
* FRR running on dataplane nodes
* OVN Agent configured with ovn-bgp extension at dataplane
* IPv6 configured at controlplane

The OCP cluster consists on the following nodes:
* 3 OCP master nodes
* 3 OCP worker nodes
* 1 OCP worker node with special configuration (OCP tester node)

This DT creates an OCP cluster that includes both master and worker nodes,
instead of the usual master/worker combo nodes. The reason for this is to run
disruptive tests only on the OCP workers, which host the Openstack Control
Plane services, avoiding potential issues when OCP master nodes are disrupted
that would not be relevant when testing RHOSO high availability scenarios.

The extra OCP worker (OCP tester) is needed to run tests from it because:
* disruptive tests can be run from this worker on the other workers without
  affecting the test exection
* this worker is connected to the spine/leaf routers with a special routing
  configuration, so that it can reach the Openstack provider network
The OCP tester is configured so that only test pods (created by the
Openstack test-operator) run on it.

This DT configures both compute and networker EDPM nodes. So far, networker
nodes are needed when BGP is used on RHOSO, in order to expose routes to SNAT
traffic (OVN Gateway IPs). In other words, when RHOSO is used with BGP, the OCP
workers cannot be configured as OVN Gateways.

The OCP and EDPM nodes deployed with this DT are distributed into three
different racks. Each rack is connected to two leaves.
Hence, the distribution of the nodes in the racks is the following one:
* rack0: compute-0, networker-0, ocp-master-0, ocp-worker-0, leaf-0, leaf-1
* rack1: compute-1, networker-1, ocp-master-1, ocp-worker-1, leaf-2, leaf-3
* rack2: compute-2, networker-2, ocp-master-2, ocp-worker-2, leaf-4, leaf-5

The OCP tester (ocp-worker-3) is not included into any rack. It is not
connected to any leaves, but to a router connected to the spines, due to the
reasons described before (it needs special connectivity to reach the provider
network).

## Node topology
| Node role               | bm/vm | amount |
| ----------------------- | ----- | ------ |
| Openshift master nodes  | vm    | 3      |
| Openshift worker nodes  | vm    | 4      |
| Openstack Computes      | vm    | 3      |
| Openstack Networker     | vm    | 3      |
| Leaf routers            | vm    | 6      |
| Spine routers           | vm    | 2      |
| External routers        | vm    | 1      |
| Ansible Controller      | vm    | 1      |

### Networks

| Name                                               | Type     | CIDR                    |
| -------------------------------------------------- | -------- | ----------------------- |
| Provisioning                                       | untagged | 2620:cf:cf:aaaa::/64    |
| Provider network (dataplane still using IPv4)      | untagged | 192.168.133.0/24        |
| RH OSP                                             | untagged | 2620:cf:cf:cf02::/64    |
| edpm/ocp to left leaves                            | untagged | 2620:cf::100:64:x:y/126 |
| edpm/ocp to right leaves                           | untagged | 2620:cf::100:65:x:y/126 |

## Services, enabled features and configurations

| Service          | configuration    | Lock-in coverage?  |
| ---------------- | ---------------- | ------------------ |
| Glance           | Swift            | Must have          |
| Swift            | (default)        | Must have          |
| Heat             | (default)        | Must have          |
| frr              | dataplane        | Must have          |
| neutron-ovn      | dataplane        | Must have          |

## Considerations/Constraints

1. Virtual networks should be created to connect the nodes to the routers.
2. All the VMs that are neither Openstack nor Openshift nodes, i.e. those that
   act as routers, need to be properly configured in order to support the BGP
   protocol.
3. The spine/leaf topology separates the overcloud nodes into different L2
   network segments, called racks. Each rack includes two leaves, some OCP
   nodes and some EDPM nodes.
4. A separate provisioning network is necessary to install Openstack on those
   nodes.
5. Once Openstack is installed on them, dataplane connectivity is achieved
   using the BGP protocol.
6. Tests are executed from the OCP worker to verify external connectivity.

## Repository layout

Everything you are expected to edit for this DT (the `*values.yaml` files)
lives in this directory. The kustomize logic shared by all the BGP DTs lives
in [dt/bgp](../../../dt/bgp/README.md), which describes the Components this
DT uses and how the EDPM values are layered.

## Stages

All stages must be executed in the order listed below. Everything is required unless otherwise indicated.

1. [Configure taints on the OCP worker](configure-taints.md)
2. [Install the OpenStack K8S operators and their dependencies](../../common/)
3. [Apply metallb customization required to run a speaker pod on the OCP tester node (common to bgp_dt01)](../bgp_dt01/metallb/)
4. [Configuring networking and deploy the OpenStack control plane](control-plane.md)
5. [Configure and deploy the dataplane - networker and compute nodes](data-plane.md)
