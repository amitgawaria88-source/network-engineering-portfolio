# Nova Systems Ltd — Dublin Site Network

Enterprise LAN build for a fictional 3-site Irish company (150 users). This repository
covers the Dublin HQ site: VLAN segmentation, inter-VLAN routing and DHCP.

Built in Cisco Packet Tracer on IOS 15.x — one ISR 2911 router and two Catalyst 2960
switches.

---

## What was required

Staff, IT and Guest traffic needed to be separated, but departments still had to reach
shared services. Manually addressing 150 machines wasn't practical, so addressing had to
be dynamic. The design also needed to hold up when the Cork and Galway sites are added
later.

## Addressing

| VLAN | Name | Subnet | Gateway | Reserved |
|------|------|--------|---------|----------|
| 10 | Staff | 192.168.10.0/24 | 192.168.10.1 | .1 – .9 |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 | .1 – .9 |
| 30 | Guest | 192.168.30.0/24 | 192.168.30.1 | .1 – .9 |

The gateway sits at `.1` on every subnet and `.1–.9` is excluded from DHCP, leaving room
for servers and printers without resizing scopes later. Keeping this consistent means the
same pattern can be copied to Cork and Galway.

![Topology](screenshots/01-topology.png)

---

## Configuration

**VLANs and trunking.** Access ports assigned per department on the access switch;
switch-to-switch and switch-to-router links configured as 802.1Q trunks. All three VLANs
confirmed active and forwarding across both trunk links.

**Inter-VLAN routing.** Three sub-interfaces on the router's `GigabitEthernet0/0`, each
tagged with its VLAN ID and acting as that subnet's gateway:

```
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
```

Router-on-a-Stick was chosen over a Layer 3 switch because the site has a single uplink
and low inter-VLAN volume. At higher throughput an L3 switch with SVIs would be the
better option, since the single trunk becomes a bottleneck.

**DHCP.** Three scopes on the router. Each request is matched to the correct scope by the
sub-interface it arrives on, so no relay configuration is needed at this site.

![VLANs](screenshots/02-vlan-brief.png)
![Router sub-interfaces](screenshots/05-router-subinterfaces.png)
![DHCP bindings](screenshots/07-dhcp-bindings.png)

---

## Testing

| Test | Result |
|------|--------|
| Host to host within VLAN 10 | 0% loss |
| Host to gateway | 0% loss |
| VLAN 10 → VLAN 20 and VLAN 30 | 0% loss |
| `tracert` to VLAN 20 host | Single hop via 192.168.10.1 |
| DHCP allocation | 4/4 clients, correct scopes |

![Connectivity testing](screenshots/08-intervlan-ping-test.png)

The traceroute confirms traffic actually transits the router rather than switching
locally, and the TTL of 127 on inter-VLAN replies backs this up — one hop from the
default 128.

---

## Problem hit during the build

The access switch kept logging:

```
%CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on
FastEthernet0/1 (10), with Switch FastEthernet0/2 (1)
```

`show cdp neighbors` showed a 2960 switch on Fa0/1, not the workstation the port had been
configured for. The uplink to the core switch had been set as an access port in VLAN 10,
so its native VLAN didn't match the core switch's VLAN 1.

Fixing it meant reconfiguring Fa0/1 as a trunk, then using `show interfaces status` to map
every connected port to its actual device before reassigning the access VLANs. Three ports
had been assigned against an assumed cable layout rather than the real one.

The lesson: check the physical port mapping with CDP before applying VLAN configuration,
rather than trusting the cable plan.

---

## Contents

```
configs/          Running configurations for all three devices
packet-tracer/    Four .pkt files, one per build phase
screenshots/      Verification output
```

## Still to do

Cork and Galway sites over WAN links, OSPF between sites, BGP for a simulated ISP peering,
ACLs to keep the Guest VLAN off internal subnets, link redundancy with failover testing,
and management hardening (SSH, port security).

---

Amit
