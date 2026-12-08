# 02 — IPv4/IPv6 Routing, OSPF, and Edge Connectivity

Cisco Packet Tracer project covering routed enterprise connectivity, static and floating static routes, IPv6, OSPFv2, route selection, default-route propagation, NAT/PAT, and ACLs.

![Annotated OSPF and edge-routing topology](assets/annotated-topology-and-results.png)

## Topology and addressing

The main routed topology used:
- R1-HQ: `192.168.10.1/24` on Gi0/0 and `10.0.12.1/30` on Gi0/1.
- R2-BRANCH: `192.168.20.1/24` on Gi0/0 and `10.0.12.2/30` on Gi0/1.
- During the dual-path OSPF exercise, a second transit network `10.0.23.0/30` was used on Gi0/2 at both routers.
- For the ISP/default-route and NAT exercises, R1 Gi0/2 was repurposed as `203.0.113.2/30`, connected to R3-ISP `203.0.113.1/30`.
- R3-ISP connected to an external server network `198.51.100.0/24`; the server address was `198.51.100.10`.

## IPv4 static and floating static routes

Example primary and backup route from R1-HQ to the Branch LAN:

```cisco
ip route 192.168.20.0 255.255.255.0 10.0.12.2
ip route 192.168.20.0 255.255.255.0 10.0.23.2 10
```

The lower administrative distance (AD 1) is preferred. The floating route (AD 10) is installed when the primary route is unavailable. A corresponding reverse route was configured on R2.

Verification:

```cisco
show ip route 192.168.20.0
show running-config | include ip route
```

## IPv6 addressing and floating static routes

IPv6 forwarding was enabled on both routers:

```cisco
ipv6 unicast-routing
```

Example R1 interface addresses:
- Gi0/0: `2001:DB8:10::1/64`
- Gi0/1: `2001:DB8:12::1/64`
- Gi0/2 (during dual-path exercise): `2001:DB8:23::1/64`

Example R2 interface addresses:
- Gi0/0: `2001:DB8:20::1/64`
- Gi0/1: `2001:DB8:12::2/64`
- Gi0/2 (during dual-path exercise): `2001:DB8:23::2/64`

R1 routes to Branch:

```cisco
ipv6 route 2001:DB8:20::/64 2001:DB8:12::2
ipv6 route 2001:DB8:20::/64 2001:DB8:23::2 10
```

R2 routes to HQ:

```cisco
ipv6 route 2001:DB8:10::/64 2001:DB8:12::1
ipv6 route 2001:DB8:10::/64 2001:DB8:23::1 10
```

The primary route was selected at AD 1. During the primary-link shutdown, the backup route was selected at AD 10 and end-to-end PC pings succeeded. The primary link was restored afterward.

## OSPFv2 single-area configuration

Process ID 10, Area 0, R1 router ID `1.1.1.1`, and R2 router ID `2.2.2.2`.

R1-HQ example:

```cisco
router ospf 10
 router-id 1.1.1.1
 network 192.168.10.0 0.0.0.255 area 0
 network 10.0.12.0 0.0.0.3 area 0
 passive-interface gigabitEthernet 0/0
```

R2-BRANCH example:

```cisco
router ospf 10
 router-id 2.2.2.2
 network 192.168.20.0 0.0.0.255 area 0
 network 10.0.12.0 0.0.0.3 area 0
 passive-interface gigabitEthernet 0/0
```

The LAN interfaces remained passive while their networks were advertised. The transit link formed a FULL adjacency.

## OSPF troubleshooting exercises

Two deliberate faults were introduced and corrected:
1. Area ID mismatch on R2's primary transit interface. The adjacency and remote OSPF routes were lost; restoring Area 0 re-established the neighbor.
2. Hello interval mismatch (R2 Gi0/1 changed to 5 seconds while R1 remained at 10 seconds). Restoring the matching 10-second Hello interval returned the adjacency to FULL.

Useful commands:

```cisco
show ip ospf neighbor
show ip ospf interface brief
show ip ospf interface gigabitEthernet 0/1
show ip protocols
show ip route ospf
show ip route
show logging
```

## OSPF cost and alternate path

During a separate dual-transit exercise, both transit networks were advertised into Area 0. Gi0/1 retained cost 1, while Gi0/2 was configured with OSPF cost 50 on both routers.

```cisco
interface gigabitEthernet 0/2
 ip ospf cost 50
```

Both adjacencies reached FULL. The primary route was selected with metric 2. When the primary transit link was shut down, traffic used the alternate OSPF path; PC pings over the backup path succeeded. The primary link was restored afterward.

## OSPF default route propagation and ISP

R1-HQ had a static default route to R3-ISP:

```cisco
ip route 0.0.0.0 0.0.0.0 203.0.113.1
```

R1 advertised the default into OSPF:

```cisco
router ospf 10
 default-information originate
```

The `always` keyword was not used. R2 learned:

```text
O*E2 0.0.0.0/0 [110/1] via 10.0.12.1
```

R1's default route was:

```text
S* 0.0.0.0/0 [1/0] via 203.0.113.1
```

The external server was `198.51.100.10`. From the Branch PC, ping succeeded and traceroute showed the path through R2, R1, R3-ISP, and the external server.

## NAT/PAT

R1 used Gi0/0 and Gi0/1 as NAT inside interfaces and Gi0/2 as NAT outside.

```cisco
access-list 1 permit 192.168.10.0 0.0.0.255
access-list 1 permit 192.168.20.0 0.0.0.255

interface gigabitEthernet 0/0
 ip nat inside
interface gigabitEthernet 0/1
 ip nat inside
interface gigabitEthernet 0/2
 ip nat outside

ip nat inside source list 1 interface gigabitEthernet 0/2 overload
```

Both HQ (`192.168.10.10`) and Branch (`192.168.20.10`) translated to the shared inside-global address `203.0.113.2`. NAT translation output and successful external pings were verified.

A troubleshooting exercise removed the Branch permit entry from ACL 1. Branch translation failed while HQ translation remained eligible. Restoring the Branch permit restored PAT translations and successful pings.

## Extended ACL

A named extended ACL was applied inbound on R1 Gi0/1 to block Branch HTTP access to the external test server while allowing other Branch IP traffic and OSPF control packets.

```cisco
ip access-list extended BRANCH-WEB-RESTRICTION
 deny tcp 192.168.20.0 0.0.0.255 host 198.51.100.10 eq 80
 permit ospf any any
 permit icmp 192.168.20.0 0.0.0.255 any
 permit ip 192.168.20.0 0.0.0.255 any

interface gigabitEthernet 0/1
 ip access-group BRANCH-WEB-RESTRICTION in
```

The destination port qualifier (`eq 80`) appears after the destination address. Branch HTTP was blocked, Branch ICMP remained permitted, and HQ traffic was unaffected because it entered through a different interface.

## Verification commands

```cisco
show ip route
show ip route ospf
show ip route 0.0.0.0
show ip ospf neighbor
show ip ospf interface brief
show ip protocols
show ipv6 route
show ip nat translations
show ip nat statistics
show access-lists
show ip interface gigabitEthernet 0/1
```

## Packet Tracer file

Save the `.pkt` file from Packet Tracer into this folder as:

`packet-tracer-files/OSPF-lab.pkt`

No passwords, key material, or real customer configurations belong in this public repository.
