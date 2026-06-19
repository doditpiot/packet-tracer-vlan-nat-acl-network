# Packet Tracer VLAN, NAT and ACL Network

**Author:** HAMAILI Ahmed-Imad

This repository contains a Cisco Packet Tracer network lab built around a small routed enterprise-style topology. The goal is to show how a network can be segmented with VLANs, routed through router interfaces and subinterfaces, controlled with ACLs, and connected to an external network using NAT.

The Packet Tracer file is included in `packet-tracer/network-lab.pkt`. The PDF brief is not included in the repository. The documentation below keeps the useful technical content: addressing, VLAN design, router roles, NAT behavior, ACL rules, routing tables and verification commands.

## Topology overview

![Network topology](docs/screenshots/network-topology.png)

The lab is split into three main zones:

1. **Internal network** using `192.168.1.0/24`, divided into smaller `/26` networks and VLANs.
2. **Transit network** between the two routers using `10.0.0.0/8`.
3. **Remote server network** using `202.15.13.0/24`, where the external server is placed.

The public NAT pool used in the lab is based on the `193.13.13.0/24` range.

![Architecture diagram](docs/figures/network-architecture.png)

## Addressing plan

| Area | Network | Main devices | Gateway / interface |
| --- | --- | --- | --- |
| Remote network | `202.15.13.0/24` | Remote FTP/HTTP server `202.15.13.4` | Router1 `202.15.13.254` |
| Router link | `10.0.0.0/8` | Router0 and Router1 serial link | Router0 `10.0.0.1`, Router1 `10.0.0.2` |
| Subnet 4 | `192.168.1.0/26` | Local HTTP server and PCs | Router0 `192.168.1.63` |
| VLAN 20 | `192.168.1.64/26` | PC3 and PC4 | Router0 `192.168.1.127` |
| VLAN 30 | `192.168.1.128/26` | PC5 and PC6 | Router0 `192.168.1.190` |
| VLAN 10 | `192.168.1.192/26` | PC1 and PC2 | Router0 `192.168.1.254` |

The internal network is not kept as one flat LAN. It is split into broadcast domains so that traffic can be controlled more precisely. VLAN 10 and VLAN 30 are configured on Switch1, and Router0 uses 802.1Q subinterfaces to act as the default gateway for those VLANs.

## VLAN design

Switch1 separates hosts into VLANs.

![Switch VLAN brief](docs/screenshots/switch1-vlan-brief.png)

Observed VLAN mapping:

| VLAN | Purpose | Access ports |
| --- | --- | --- |
| VLAN 10 | Blue group / PC1 and PC2 | `Fa0/1`, `Fa0/2` |
| VLAN 30 | Pink group / PC5 and PC6 | `Fa0/3`, `Fa0/4` |
| VLAN 1 | Default VLAN / unused access ports | remaining unused ports |

The uplink from Switch1 to Router0 is configured as a trunk:

![Switch trunk status](docs/screenshots/switch1-trunk-status.png)

The trunk uses `802.1Q` encapsulation and carries the VLANs used in the lab. This is the part that makes inter-VLAN routing possible: each VLAN stays isolated on the switch, then Router0 routes between the VLAN gateways when allowed.

![VLAN segmentation](docs/figures/vlan-segmentation.png)

## Router-on-a-stick on Router0

Router0 is the main internal router. It handles:

- default gateway addresses for the local networks;
- VLAN subinterfaces;
- static routing toward Router1;
- NAT for internal-to-public translation;
- ACL filtering.

The VLAN subinterfaces visible in the configuration are:

```txt
interface GigabitEthernet0/0/0.10
 encapsulation dot1Q 10
 ip address 192.168.1.254 255.255.255.192
 ip access-group 100 in

interface GigabitEthernet0/0/0.30
 encapsulation dot1Q 30
 ip address 192.168.1.190 255.255.255.192

interface GigabitEthernet0/0/1
 ip address 192.168.1.62 255.255.255.192
 ip nat inside
 ip access-group 110 out
```

Screenshot from Router0:

![Router0 running configuration](docs/screenshots/router0-running-config.png)

## Static routing

The lab uses static routes instead of a dynamic routing protocol. This keeps the behavior easy to inspect in Packet Tracer.

On Router0, the default route sends unknown traffic toward Router1:

```txt
ip route 0.0.0.0 0.0.0.0 10.0.0.2
```

On Router1, the default route sends return traffic toward Router0:

```txt
ip route 0.0.0.0 0.0.0.0 10.0.0.1
```

Router0 routing table:

![Router0 routing table](docs/screenshots/router0-routing-table.png)

Router1 routing table:

![Router1 routing table](docs/screenshots/router1-routing-table.png)

## NAT behavior

NAT is configured on Router0. The idea is to allow internal private addresses to reach the outside side of the lab using a translated address.

The NAT part visible in the Router0 configuration is:

```txt
ip nat pool public-access 193.13.13.6 193.13.13.6 netmask 255.255.255.0
ip nat inside source list 1 pool public-access overload
ip nat inside source static 192.168.1.2 193.13.13.5
```

The lab uses two NAT ideas:

- **PAT / overload** for hosts matching ACL 1, so several internal hosts can share the public address from the pool.
- **Static NAT** for the internal HTTP server `192.168.1.2`, mapped to `193.13.13.5`.

Observed NAT translation:

```txt
Inside global: 193.13.13.5
Inside local : 192.168.1.2
```

![NAT and ACL output](docs/screenshots/router0-routing-nat-acl.png)

## ACL rules

ACLs are used to define what is allowed and what is blocked. In this lab they are not just decorative: they are placed on Router0 interfaces and affect traffic between subnets.

Observed ACLs on Router0:

```txt
access-list 1 permit 192.168.1.0 0.0.0.63

access-list 100 permit ip host 192.168.1.193 any
access-list 100 deny tcp 192.168.1.192 0.0.0.63 host 192.168.1.3 eq telnet
access-list 100 permit ip any any

access-list 110 permit tcp any host 192.168.1.2 eq www
access-list 110 deny ip any host 192.168.1.2
access-list 110 permit ip any any
```

What these ACLs do:

| ACL | Role |
| --- | --- |
| ACL 1 | Selects the `192.168.1.0/26` subnet for NAT overload. |
| ACL 100 | Allows PC1, blocks Telnet from VLAN 10 toward host `192.168.1.3`, then allows the rest. |
| ACL 110 | Allows HTTP access to the internal server `192.168.1.2`, blocks other traffic to that server, then allows the rest. |

The important point is the order of the lines. Cisco ACLs are processed from top to bottom. The first matching rule is applied, and the rest of the ACL is ignored for that packet.

![Packet flow](docs/figures/packet-flow-nat-acl-routing.png)

## Router1 role

Router1 represents the remote side of the network. It connects the remote server LAN and the serial link to Router0.

Relevant interfaces:

```txt
interface GigabitEthernet0/0/0
 ip address 202.15.13.254 255.255.255.0

interface Serial0/1/0
 ip address 10.0.0.2 255.0.0.0
 clock rate 2000000

ip route 0.0.0.0 0.0.0.0 10.0.0.1
```

![Router1 configuration](docs/screenshots/router1-running-config.png)

## Verification checklist

Use these commands in Packet Tracer to check the lab.

### Routers

```txt
enable
show running-config
show ip interface brief
show ip route
show access-lists
show ip nat translations
show ip nat statistics
show protocols
```

### Switch1

```txt
enable
show running-config
show vlan brief
show interfaces trunk
show interfaces status
show mac address-table
```

### End hosts

From PCs, test default gateway reachability, inter-VLAN routing and remote server access:

```txt
ipconfig
ping 192.168.1.254
ping 192.168.1.190
ping 192.168.1.63
ping 202.15.13.4
```

For HTTP tests, open the Packet Tracer web browser and test:

```txt
http://192.168.1.2
http://202.15.13.4
```

The complete command list is also available in:

```txt
commands/verification-commands.txt
```

## Repository layout

```txt
packet-tracer/
  network-lab.pkt

configs/
  router0-notes.cfg
  router1-notes.cfg
  switch1-notes.cfg

commands/
  verification-commands.txt
  test-plan.md

docs/
  screenshots/
  figures/

scripts/
  windows/
  linux/
```

## Opening the Packet Tracer file

Open this file with Cisco Packet Tracer:

```txt
packet-tracer/network-lab.pkt
```

On Windows you can also use:

```bat
scripts\windows\open-lab.bat
```

## Notes

The passwords visible in some screenshots are lab credentials from the Packet Tracer exercise. They are not production credentials. The goal of this repository is to document the network behavior and the protocol configuration, not to provide a secure production template.
