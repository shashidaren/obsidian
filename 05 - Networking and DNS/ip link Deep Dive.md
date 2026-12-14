# ip link Deep Dive

## Concept

`ip link` manages network interfaces: state (UP/DOWN), MTU, MAC, master (bridge/bond), VLAN, and type-specific options. It is the modern replacement for `ifconfig` for everything except address configuration (`ip addr`).

“The link is up” and “the interface is UP” are different. Carrier (physical link) and administrative state are separate.

## Why it matters

- A bond or bridge that looks configured in the file is not forwarding until the slaves are enslaved and the master is UP.
- MTU mismatches are silent until a large packet disappears. `ip link` shows the MTU the kernel is actually using.
- Promiscuous mode, VLAN offload, and `txqueuelen` are visible here and are common reasons a capture or a tunnel misbehaves.

## Mental Model

```
ip link show
    admin state (UP/DOWN)
    carrier (LOWER_UP or NO-CARRIER)
    mtu, qdisc, master, type

ip link set dev eth0 up
ip link set dev eth0 mtu 9000
ip link set dev eth0 master br0
ip link set dev eth0 nomaster
```

LOWER_UP means the NIC sees carrier. UP without LOWER_UP is an interface that is administratively up but has no link (cable, switch port, hypervisor vNIC).

## Key Commands

```bash
# All interfaces, brief
ip -br link

# One interface, full
ip link show dev eth0

# Bring up / down
ip link set dev eth0 up
ip link set dev eth0 down

# MTU
ip link set dev eth0 mtu 9000

# Enslave to a bridge or bond
ip link set dev eth0 master br0
ip link set dev eth0 nomaster

# Promiscuous (for a capture that must see non-local frames)
ip link set dev eth0 promisc on

# VLAN
ip link add link eth0 name eth0.100 type vlan id 100
ip link set dev eth0.100 up
```

Watch carrier changes:

```bash
ip monitor link
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| UP but NO-CARRIER | Cable, switch port, hypervisor link | `ip link`, switch, `ethtool` |
| Packets >1500 disappear | MTU mismatch on the path | `ip link` mtu on both ends, `tracepath` |
| Bridge has no connectivity | Slave not enslaved or slave is DOWN | `ip link show master br0` |
| Capture misses traffic | Offload or not promiscuous | `ethtool -k`, `ip link` promisc |
| VLAN interface exists but no traffic | Parent down, or switch not tagging | parent state, `tcpdump -e` |
| `RTNETLINK answers: Device or resource busy` | Interface in use by a bond/bridge/namespace | `ip link`, `ip netns` |

## Investigation Tips

- `ip -br link` is the first command. NO-CARRIER is a physical or virtual-link problem, not a routing problem.
- MTU is per interface. A bond inherits; a VLAN usually inherits the parent. A tunnel has its own. Check every hop you control.
- `ip monitor link` in a second terminal while you reproduce a flap. The timestamp of the carrier loss is the start of the incident.
- After you change MTU or enslave an interface, existing connections may black-hole until they retransmit or are restarted. New connections see the new state.
- In a container or netns, `ip link` shows only that namespace’s interfaces. The host veth peer is a different interface in the root namespace.

## Related Notes

- [[Bonds Bridges VLANs and ethtool]]
- [[ethtool Deep Dive]]
- [[ip Deep Dive]]
- [[Network Namespaces]]
- [[Dummy VETH and Macvlan]]
- [[Path MTU Discovery and Blackholes]]

## Personal Lessons Learned

- A “network down” on a VM was NO-CARRIER on the virtio interface. The hypervisor had detached the NIC during a migration and never reattached it. `ip link` showed the state in two seconds; the guest OS was innocent.
- Jumbo frames were enabled on the host and the switch, but the bond inside the guest was still 1500. Large NFS writes hung. `ip link` on the guest bond was the missing check.
