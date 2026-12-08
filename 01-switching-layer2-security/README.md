# 01 — Enterprise Switching & Layer 2 Security

Cisco Packet Tracer project covering VLAN segmentation, DHCP services, Layer 2 security controls, and secure device management.

![Annotated switching and security topology](assets/annotated-topology-and-results.png)

## Objectives

- Segment users and services into VLANs.
- Configure access ports and 802.1Q trunks.
- Provide DHCP addressing for client VLANs.
- Enable DHCP Snooping and define trusted/untrusted interfaces.
- Enable DAI for a selected VLAN and configure DAI trust.
- Configure sticky MAC Port Security and recover an err-disabled access port.
- Configure SSH version 2 for secure remote management.

## Example VLAN and addressing plan

The switching environment used VLANs for administration, sales, servers, management, and a security test segment. The security exercise used VLAN 40.

| VLAN | Role | Example network |
|---:|---|---|
| 10 | Admin | 192.168.100.0/26 |
| 20 | Sales | 192.168.100.64/27 |
| 40 | Servers / security test | 192.168.100.96/28 |
| 99 | Management | 192.168.100.112/29 |
| 999 | Native VLAN | No user subnet assigned |

For VLAN 40, the Layer 3 gateway was `192.168.100.97/28`, the DHCP server used `192.168.100.100/28`, and the test client received `192.168.100.101/28` with the gateway `192.168.100.97`.

## Example switch configuration

### VLANs and access port

```cisco
vlan 10
 name ADMINS
vlan 20
 name SALES
vlan 40
 name SERVERS
vlan 99
 name MANAGEMENT
vlan 999
 name NATIVE

interface fastEthernet 0/12
 switchport mode access
 switchport access vlan 40
```

### DHCP Snooping

```cisco
ip dhcp snooping
ip dhcp snooping vlan 40

interface fastEthernet 0/10
 ip dhcp snooping trust
```

Fa0/10 was the legitimate DHCP server port. Client and rogue-server ports remained untrusted. DHCP Snooping recorded the client binding after a fresh DHCP lease transaction.

### Dynamic ARP Inspection

```cisco
ip arp inspection vlan 40

interface fastEthernet 0/10
 ip arp inspection trust

interface fastEthernet 0/23
 ip arp inspection trust
```

DAI trust is configured separately from DHCP Snooping trust. Fa0/12 (client) and Fa0/13 (rogue server) remained untrusted.

### Port Security

```cisco
interface fastEthernet 0/12
 switchport mode access
 switchport access vlan 40
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
```

The switch learned the authorized PC's sticky MAC address. When a different MAC address was connected, the switch recorded a security violation and placed Fa0/12 into an error-disabled/secure-shutdown state. After the original PC was reconnected and the interface was shut/no-shut, the authorized sticky MAC was present and the port returned to Secure-up.

## SSH device management

The router management exercise included a local user, domain name, RSA key generation, SSH version 2, and SSH-only VTY access.

Example structure (use unique lab credentials; no real secrets are included):

```cisco
ip domain-name ccna.local
username netadmin secret <REPLACE_WITH_LAB_SECRET>
enable secret <REPLACE_WITH_LAB_ENABLE_SECRET>
crypto key generate rsa
ip ssh version 2

line vty 0 4
 login local
 transport input ssh
```

Verification included `show ip ssh`, `show crypto key mypubkey rsa`, `show privilege`, and `show running-config | section line vty`. An SSH login reached privilege level 15 after the enable secret was configured.

## Verification commands

```cisco
show vlan brief
show interfaces status
show interfaces trunk
show ip dhcp snooping
show ip dhcp snooping binding
show ip arp inspection vlan 40
show ip arp inspection interfaces
show ip arp inspection statistics vlan 40
show port-security
show port-security interface fastEthernet 0/12
show mac address-table interface fastEthernet 0/12
show ip ssh
show running-config | section line vty
```

## Troubleshooting exercise: Port Security

Observed rogue MAC address: `0005.5E47.06C6`.

Observed authorized sticky MAC after recovery: `000A.F373.2A4A`.

The violation mode was `shutdown`; `show port-security interface fa0/12` reported `Secure-shutdown` and the violation counter incremented. After replacing the rogue device with the original PC and cycling the interface, the port returned to `Secure-up`.

## DHCP Snooping and DAI test notes

- The DHCP Snooping binding table recorded the test client on VLAN 40 / Fa0/12.
- When the legitimate DHCP server was disabled and only the rogue DHCP server was available on an untrusted port, the client failed to obtain a DHCP lease.
- DAI was enabled for VLAN 40 and the inspection counters were reviewed.
- The ARP-spoof simulation did not increment DAI drop/failure counters in this Packet Tracer run; successful spoof rejection is therefore not claimed.

## Packet Tracer file

Save the `.pkt` file from Packet Tracer into this folder as:

`packet-tracer-files/Switch-DHCP-Security-lab.pkt`

Do not commit screenshots or configurations containing credentials or personal machine paths.
