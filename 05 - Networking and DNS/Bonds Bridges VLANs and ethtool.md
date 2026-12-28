# Bonds Bridges VLANs and ethtool

## Concept

Linux can present several virtual network devices on top of physical NICs:

- **Bond** — aggregates slaves for bandwidth or failover (modes 0–6, most commonly 1 active-backup and 4 802.3ad).
- **Bridge** — software switch; ports are enslaved interfaces (or tap/veth). Used by libvirt, containers, and some bare-metal designs.
- **VLAN** — 802.1Q subinterface (`eth0.100` or `vlan100@eth0`).
- **macvlan / ipvlan** — give a container or VM its own MAC/IP on the parent without a full bridge.

`ethtool` is the tool that talks to the driver: link speed/duplex, ring buffers, offloads, and hardware error counters.

## Why it matters

- A bond in the wrong mode, or a switch that does not have LACP configured, produces a link that is “up” but drops or blackholes traffic under load.
- Bridge hairpinning, missing VLAN tags, or a slave that is still in the bridge after a cable move are classic “it works from the host, not from the VM” failures.
- `ethtool -S` error counters (rx_missed, tx_timeout, crc) climb before the application notices.
- Offloads that are fine for performance make `tcpdump` on the host lie; see [[NIC Offloads TSO GSO GRO]].

## Mental Model

```
physical NIC (or bond)
  → optional VLAN subinterface
      → optional bridge port
          → optional macvlan / veth / tap
              → container or VM

Bond modes (practical subset):
  1  active-backup     simple failover, no switch config
  4  802.3ad           needs LACP on the switch; best bandwidth
  0/2/5/6            various balance; easy to misconfigure

Bridge vs macvlan:
  bridge = full L2 switch, STP, forwarding database
  macvlan = parent NIC clones MACs; no learning switch
```

Link flaps often show up first as carrier changes in `dmesg` or as bond “slave down” events, not as application errors.

## Key Commands

```bash
# Topology
ip -br link
ip -d link show type bond
ip -d link show type bridge
ip -d link show type vlan
cat /proc/net/bonding/bond0
bridge link
bridge vlan

# ethtool on the physical (or bond slave)
ethtool eth0                  # speed, duplex, link
ethtool -S eth0 | grep -E -i 'err|drop|fifo|miss|crc|timeout'
ethtool -g eth0               # ring buffers
ethtool -k eth0               # offloads
ethtool -i eth0               # driver/firmware

# Temporary speed/duplex (prefer autoneg)
# ethtool -s eth0 speed 1000 duplex full autoneg off

# Bond status
cat /sys/class/net/bond0/bonding/mode
cat /sys/class/net/bond0/bonding/slaves
cat /sys/class/net/bond0/bonding/active_slave
```

VLAN creation (example):

```bash
ip link add link eth0 name eth0.100 type vlan id 100
ip link set eth0.100 up
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Bond “up”, half the bandwidth or drops | Mode 4 without LACP, or one slave down | `/proc/net/bonding`, switch config |
| Failover does not happen | Wrong mode, or miimon too high | bonding mode, `miimon` |
| VM/container cannot talk, host can | Bridge port missing, VLAN tag, or macvlan mode | `bridge link`, `bridge vlan` |
| Link flaps | Cable, optics, speed/duplex mismatch, or NIC firmware | `dmesg`, `ethtool`, `-S` errors |
| `ethtool -S` rx_missed climbing | Rings too small or CPU cannot keep up | `-g`, softirq, [[Softirqs and NAPI]] |
| Capture looks wrong (giant pkts, bad csum) | Offloads | [[NIC Offloads TSO GSO GRO]] |
| Speed stuck at 100/half | Autoneg failure or bad cable | `ethtool`, try different cable/port |
| Traffic works until reboot | udev or network config did not recreate the bond/VLAN | config files, `networkctl` / NM |

## Investigation Tips

- Always look at the **physical slave** with `ethtool`, not only the bond or bridge device. The bond device often has no hardware counters.
- Mode 1 is the safe default when you cannot coordinate with the network team. Mode 4 is better only when both sides agree on LACP.
- A bridge that has STP enabled can blackhole traffic for 30 s after a port comes up. Know whether you want STP.
- Link flaps in `dmesg` + rising `ethtool -S` error counters = hardware or cable until proven otherwise.
- After changing rings or offloads, the change is runtime-only unless a udev rule or the network config reapplies it.
- Cloud vNICs often ignore speed/duplex requests and have limited ethtool support. The counters that exist are still useful.

## Related Notes

- [[NIC Offloads TSO GSO GRO]]
- [[TCP IP Troubleshooting Model]]
- [[systemd-networkd]]
- [[Softirqs and NAPI]]
- [[Dummy VETH and Macvlan]]
- [[Troubleshooting Methodology]]
- [[ip link Deep Dive]]
- [[Bonding Deep Dive]]

## Personal Lessons Learned

- A “random packet loss” bond was mode 4 on one side and static LAG on the switch. It worked at low traffic and fell over under backup load. `/proc/net/bonding` showed the LACP partner as down; we had been looking at application metrics.
- I disabled TSO on a bond slave “to clean up a capture” and left it off. Softirq CPU rose and the original latency ticket got worse. Now every ethtool change is noted with the exact `-K` line and a reminder to reverse it.
