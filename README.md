# EtherChannel Lab: LACP Link Aggregation

## Overview

This lab bundles four physical links between two Cisco switches into one logical link using EtherChannel with LACP.

It starts with four separate links so Spanning Tree Protocol (STP) can be seen blocking the redundant ones. The links are then combined into a port channel, which STP treats as a single connection, so all four can forward traffic.

## Objectives

- Observe how STP handles multiple independent links between two switches.
- Configure an LACP EtherChannel using four physical interfaces.
- Configure the port channel as an 802.1Q trunk carrying two VLANs.
- Verify that STP sees the bundle as one logical link.
- Test that connectivity survives the loss of a member link.
- Troubleshoot mismatched EtherChannel settings.

<!-- Add your video link, then move this line out of the comment:
## [Video Demonstration](PASTE-LINK-HERE)
-->

## Network Topology

<!-- Drag your Packet Tracer screenshot here in the GitHub editor -->

```text
 PC1 (VLAN 10) --+                                 +-- PC3 (VLAN 10)
                 |         Fa0/1 - Fa0/4           |
                SW1 ============================= SW2
                 |         Port-channel 1          |
 PC2 (VLAN 20) --+                                 +-- PC4 (VLAN 20)
```

**Devices Used**
- 2x Cisco 2960 Switches
- 4x End Devices (PCs)

### Switch Ports

| Switch | Interface | Connects To | Role |
|---|---|---|---|
| SW1 | Fa0/1 - Fa0/4 | SW2 Fa0/1 - Fa0/4 | Port-channel 1 (trunk) |
| SW1 | Fa0/10 | PC1 | Access, VLAN 10 |
| SW1 | Fa0/11 | PC2 | Access, VLAN 20 |
| SW2 | Fa0/10 | PC3 | Access, VLAN 10 |
| SW2 | Fa0/11 | PC4 | Access, VLAN 20 |

### PC Addressing

| Device | VLAN | IP Address | Subnet Mask |
|---|---|---|---|
| PC1 | SALES (10) | 192.168.10.10 | 255.255.255.0 |
| PC2 | HR (20) | 192.168.20.10 | 255.255.255.0 |
| PC3 | SALES (10) | 192.168.10.11 | 255.255.255.0 |
| PC4 | HR (20) | 192.168.20.11 | 255.255.255.0 |

**Note:** There is no router in this lab, so PCs only communicate within their own VLAN and do not need a default gateway.

## Configuration

### 1. VLANs and Access Ports (SW1 and SW2)

```cisco
vlan 10
 name SALES
vlan 20
 name HR
exit
interface fa0/10
 switchport mode access
 switchport access vlan 10
interface fa0/11
 switchport mode access
 switchport access vlan 20
```

### 2. Set the Root Bridge (SW1 only)

```cisco
spanning-tree vlan 10,20 root primary
```

### 3. Four Separate Trunks (SW1 and SW2)

```cisco
interface range fa0/1 - 4
 switchport mode trunk
 switchport trunk allowed vlan 10,20
```

Before building the bundle, run `show spanning-tree vlan 10` on SW2. One link should be forwarding and the other three should be blocking.

### 4. Build the EtherChannel (SW1 and SW2)

Shut the member ports down first so the two switches are never running mismatched settings on live links.

```cisco
interface range fa0/1 - 4
 shutdown
 channel-group 1 mode active
exit
interface port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
```

Once both switches are configured, bring the links back up on each one:

```cisco
interface range fa0/1 - 4
 no shutdown
```

## Verification

| Command | What to Look For |
|---|---|
| `show etherchannel summary` | `Po1(SU)` with all four ports marked `(P)` |
| `show interfaces trunk` | `Po1` listed as the trunk instead of four separate ports |
| `show spanning-tree vlan 10` | `Po1` as a single forwarding port, with none blocked |
| `show etherchannel load-balance` | The method used to assign traffic to member links |

### Connectivity Testing

| Test | Expected Result |
|---|---|
| PC1 to PC3 (VLAN 10) | Successful |
| PC2 to PC4 (VLAN 20) | Successful |
| PC1 to PC4 (different VLANs) | Fails, no inter-VLAN routing |
| PC1 to PC3 after shutting down Fa0/1 on SW1 | Successful over the remaining links |

<!-- Add screenshots here: STP before the bundle, show etherchannel summary, and the failover ping -->

## Negotiation Modes

| Side A | Side B | Protocol | Forms a Channel? |
|---|---|---|---|
| Active | Active | LACP | Yes |
| Active | Passive | LACP | Yes |
| Passive | Passive | LACP | No |
| Desirable | Desirable | PAgP | Yes |
| Desirable | Auto | PAgP | Yes |
| Auto | Auto | PAgP | No |
| On | On | None | Yes |
| On | Active or Desirable | Mismatch | No |

LACP was chosen because it is an open standard that works across vendors. PAgP is Cisco proprietary.

## Troubleshooting

- Mismatched modes, such as Passive on both sides or On facing Active.
- Different speed or duplex settings between member ports.
- Different trunk mode, native VLAN, or allowed VLANs between member ports.
- Cables connected to ports outside the channel group.

```cisco
show etherchannel summary
show etherchannel port-channel
show interfaces trunk
show running-config
```

## Key Takeaways

- Adding cables between switches does not add usable bandwidth by itself, because STP blocks the redundant links.
- EtherChannel lets every member link forward while keeping the topology loop-free.
- Four 100 Mbps links provide up to 400 Mbps in total, but each traffic flow normally stays on one link, so a single transfer still tops out at 100 Mbps.
- If one member link fails, traffic moves to the remaining links.

## Skills Demonstrated

- EtherChannel configuration with LACP
- 802.1Q trunking over a port channel
- VLAN configuration
- Spanning Tree Protocol analysis
- Link redundancy testing
- Network troubleshooting

## Tools

- Cisco Packet Tracer
