# IPv4, IPv6, NAT, and VPC Pod Addressing

## Address uniqueness is different from reachability

- A public IPv4 address is globally unique while allocated. IPv4 has 32 bits, and the central pool of unallocated addresses was exhausted years ago.
- Private IPv4 ranges (`10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`) are not globally routed and can be reused in isolated networks. Together they contain about 17.9 million addresses, but that is not one shared pool that any single organization can use.
- IPv6 addresses are 128 bits. A globally unique unicast address is unique across networks, but it is not automatically reachable from the public Internet. Routing, firewalls, and cloud security rules determine reachability.
- IPv6 Unique Local Addresses (ULA), `fc00::/7`, are reserved for private routing. Locally assigned ULAs normally use `fd00::/8`. Organizations choose their own ULA prefixes rather than receiving them from a central public-address pool.

## EC2 nodes, pods, and services

- An EC2 instance normally has a private address on its network interface; a public IPv4 address is optional. In a dual-stack VPC, the instance can also have IPv6 addresses.
- With the AWS VPC CNI, a pod commonly receives its own VPC-routable IP, separate from the node's IP. Pods normally communicate using their pod IPs; a `hostNetwork` pod is an exception and shares the node's network namespace.
- In the usual IPv4 design, pod IPs are private addresses from the VPC's configured subnet CIDRs. Public IPv4 is more commonly used on a load balancer or NAT egress path than assigned to each pod. This is a common design, not an absolute requirement: VPC address planning can also use public IPv4 ranges that the organization owns.
- In an AWS VPC configured for IPv6, workloads commonly use globally unique IPv6 addresses allocated from a VPC prefix. A pod can have a globally unique address and still be reachable only within the VPC.
- A Kubernetes Service has a virtual service address separate from node and pod addresses. Whether it is IPv4, IPv6, or dual-stack depends on cluster and service configuration.

## Why NAT stretches IPv4

Network Address Translation (NAT), often combined with port translation (PAT), lets many devices use private IPv4 addresses internally while sharing a smaller number of public IPv4 addresses externally. A gateway rewrites outgoing source addresses and ports, records the mapping, and uses it to send replies to the correct device. Home routers do this; carriers can use carrier-grade NAT to share addresses across customers.

NAT conserves public IPv4 addresses; it does not create new ones. It also does not remove a cloud pod's need for a unique address inside its VPC. NAT for Internet egress reduces public-IP demand, not the number of VPC addresses required for internal pod routing. NAT can also complicate inbound connections and end-to-end troubleshooting.

## Prefix sizes

An IPv6 address has 128 bits. A `/56` fixes the first 56 bits as the network prefix, leaving `128 - 56 = 72` bits for addresses: `2^72` total. The slash number counts the fixed prefix bits, not the total address count. A `/64` has `2^64` addresses and a `/128` is one address. Cloud providers may use different subnet and allocation layouts.

## Connecting VPCs and avoiding overlap

Directly connected networks generally need non-overlapping CIDR prefixes. If two VPCs both use `10.1.0.0/16`, a router may not know which VPC contains destination `10.1.2.3`. Isolated VPCs can reuse private ranges; connecting overlapping networks usually requires NAT/remapping or another indirection rather than ordinary direct routing.

## Address allocation and cost

- AWS does not generally buy one public IPv4 from an ISP for every instance. Internet address registries delegate large blocks to network operators; IPv4 blocks may also be bought or leased on a secondary market because they are scarce.
- IPv6 prefixes are also allocated in large blocks through the registry system. Their enormous supply means they do not have the same scarcity-driven per-address economics as IPv4.
- Cloud customer charges are separate from registry costs. AWS charges for public IPv4 addresses; standard VPC IPv6 allocation does not have the same per-address hourly charge. IPAM tiers, data transfer, and other networking services can still cost money. ISP pricing and fixed-prefix fees vary.
