# Enterprise Networking Labs

Hands-on Cisco Packet Tracer practice portfolio documenting enterprise switching, routing, network services, security, and gateway redundancy.

These labs were built and tested in Cisco Packet Tracer as part of ongoing CCNA preparation. The repository focuses on practical configuration, verification, troubleshooting, and recovery—not certification claims.

## Projects

| Project | Topics | Evidence |
|---|---|---|
| [01 — Switching & Layer 2 Security](01-switching-layer2-security/README.md) | VLANs, trunks, DHCP, DHCP Snooping, DAI configuration, Port Security, SSH | Annotated topology, verified DHCP binding, Port Security violation and recovery |
| [02 — OSPF Routing](02-ospf-routing/README.md) | IPv4/IPv6 routing, OSPFv2, route selection, default route propagation, NAT/PAT, ACLs | Annotated topology, routing table examples, troubleshooting exercises |
| [03 — HSRP Gateway Redundancy](03-hsrp-gateway-redundancy/README.md) | HSRP group, virtual IP, priority, Active/Standby, preemption | Annotated topology, HSRP state and recovery results |

## What this portfolio demonstrates

- Building multi-switch and multi-router Packet Tracer topologies.
- Configuring VLAN segmentation, 802.1Q trunks, EtherChannel/LACP, and spanning tree.
- Implementing IPv4 and IPv6 addressing, static routes, floating static routes, and OSPFv2.
- Diagnosing OSPF adjacency failures caused by Area ID and Hello timer mismatches.
- Selecting routes based on OSPF cost and testing alternate paths.
- Advertising an edge default route through OSPF.
- Configuring NAT/PAT and standard/extended ACLs.
- Applying DHCP Snooping, Dynamic ARP Inspection (DAI), and switch Port Security.
- Securing remote device management with SSH.
- Testing HSRP Active/Standby election, failover, and preemption.

## Repository contents

Each project folder contains:
- `README.md` — objectives, topology, addressing, commands, verification, and observed results.
- `assets/` — annotated topology and results image.
- `packet-tracer-files/` — location for the corresponding `.pkt` project file.

The Packet Tracer `.pkt` files are not included in this initial package. Add the saved files from Packet Tracer to the matching `packet-tracer-files/` folders before publishing if you want reviewers to download and open the simulations.

## Lab limitations and evidence notes

- DAI was enabled and its VLAN 40 inspection state and counters were checked. The attempted ARP-spoofing exercise did **not** produce DAI drop counters in this Packet Tracer environment, so successful spoof-rejection is not claimed.
- IP Source Guard (`ip verify source`) was unavailable in the Packet Tracer 2960 CLI used for this exercise and was not tested.
- HSRP Active/Standby transitions and preemption were verified using `show standby brief`. A dedicated packet-loss measurement during the failover event should be added in a future run if continuous data-plane convergence is to be claimed.
- Simulator behavior and command availability can vary by Packet Tracer device model and software version.

## Security and privacy

This repository intentionally excludes:
- Passwords, password hashes, enable secrets, RSA private keys, and authentication tokens.
- Employer or customer information.
- Raw desktop screenshots that expose local machine paths or account details.

All credentials shown in example commands are placeholders. Do not commit real secrets or unredacted `show running-config` output.

## Author

Hedayat (Ed) Raastin

Unified Communications / VoIP professional expanding practical skills in enterprise networking, cloud infrastructure, and automation.

## Status

CCNA preparation in progress. This repository documents hands-on practice labs and is not a claim of certification.
