# Deployed Topologies

All validated architectures (VAs) are deployed topologies
(DTs), but not all DTs are VAs.

DTs represent CI optimizations. We design them to test lots of things
together so we can have as few of them as possible. Before proposing a
new DT to test something, consider if an update to an existing DT will
achieve the same result.

## BGP DTs

The BGP DTs (`bgp_dt01`, `bgp_dt02`, `bgp_dt04_ipv6`, `bgp_dt05`, `bgp-l3-xl`
and `dz-storage`) share their kustomize logic through the Components in
[dt/bgp](../../dt/bgp/README.md). Their directories here hold their values
and thin kustomizations that list those Components, plus any setting that
only that DT needs.
