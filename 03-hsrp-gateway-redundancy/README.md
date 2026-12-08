# 03 — HSRP Gateway Redundancy

Cisco Packet Tracer project demonstrating First Hop Redundancy Protocol (HSRP) configuration, Active/Standby election, priority, preemption, and role recovery.

![Annotated HSRP topology and results](assets/annotated-topology-and-results.png)

## Topology and addressing

| Device | Interface | Address |
|---|---|---|
| R1-EDGE | Gi0/0 | 192.168.50.2/24 |
| R2-EDGE | Gi0/0 | 192.168.50.3/24 |
| PC-CLIENT | Fa0 | 192.168.50.10/24 |
| HSRP virtual gateway | — | 192.168.50.1/24 |
| SW-ACCESS management SVI | VLAN 50 | 192.168.50.4/24 |

The PC's default gateway was `192.168.50.1`. The Layer 2 switch used `ip default-gateway 192.168.50.1` after a management IP was assigned to its VLAN 50 SVI.

## HSRP configuration

### R1-EDGE — preferred Active router

```cisco
interface gigabitEthernet 0/0
 ip address 192.168.50.2 255.255.255.0
 standby 10 ip 192.168.50.1
 standby 10 priority 110
 standby 10 preempt
```

### R2-EDGE — Standby router

```cisco
interface gigabitEthernet 0/0
 ip address 192.168.50.3 255.255.255.0
 standby 10 ip 192.168.50.1
 standby 10 priority 100
```

## Verified behavior

- Initial election: R1-EDGE became Active at priority 110; R2-EDGE became Standby at priority 100.
- R1 Gi0/0 was shut down. R2 reported itself as Active for the virtual IP.
- R1's preemption setting was verified and enabled. After R1 Gi0/0 was restored, R1 reclaimed the Active role and identified R2 at `192.168.50.3` as its peer.
- PC and switch connectivity to the virtual IP was verified during baseline testing. A dedicated packet-loss capture during the outage is recommended as an additional data-plane continuity proof.

## Verification commands

```cisco
show standby brief
show standby gigabitEthernet 0/0
show ip interface brief
show running-config interface gigabitEthernet 0/0
```

## Client configuration

PC-CLIENT:
- IP address: `192.168.50.10`
- Mask: `255.255.255.0`
- Default gateway: `192.168.50.1`

The client uses the virtual IP and does not need to change its default gateway when the Active router changes.

## Packet Tracer file

Save the `.pkt` file from Packet Tracer into this folder as:

`packet-tracer-files/HSRP Gateway Redundancy.pkt`

No passwords or private key material are included in this project.
