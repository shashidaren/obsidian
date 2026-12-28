# Bonding Deep Dive

## Concept

Linux bonding aggregates two or more physical NICs into a single logical interface. The mode determines whether you get failover only, or also bandwidth aggregation, and whether the switch must participate.

The most common production choices are mode 1 (active-backup) and mode 4 (802.3ad / LACP).

## Why it matters

- A bond that looks up but is not actually load-balancing or failing over is a common cause of "half the bandwidth" or "no failover" incidents.
- Mode 4 without matching LACP on the switch produces a link that works at low traffic and drops under load.
- Bond slaves still need individual `ethtool` attention; the bond device itself usually has no hardware error counters.

## Mental Model

```
physical NICs (slaves)
    → bond driver (mode 0–6)
        → logical bond0
            → IP, VLAN, bridge, or container

Mode 1 active-backup: one active, others standby. No switch config.
Mode 4 802.3ad: LACP negotiation. Both sides must agree.
miimon: how often the driver checks carrier (ms). Too high delays failover.
```

`/proc/net/bonding/bond0` is the authoritative runtime view.

## Key Commands

```bash
cat /proc/net/bonding/bond0
# Mode, active slave, partner status (for mode 4), miimon

ip -d link show type bond
cat /sys/class/net/bond0/bonding/mode
cat /sys/class/net/bond0/bonding/slaves
cat /sys/class/net/bond0/bonding/active_slave

# Per-slave ethtool (always)
ethtool eth0
ethtool -S eth0 | grep -E -i 'err|drop|crc|timeout'
```

Typical config snippet (systemd-networkd or traditional):

```
# mode 1 example
Bond=bond0
BondMode=active-backup
BondMiiMonitor=100
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Bond up, low bandwidth or drops under load | Mode 4 without LACP, or one slave down | `/proc/net/bonding`, switch | 
| Failover does not occur | Wrong mode or miimon too high | mode, `miimon` value |
| LACP partner shows down | Switch not configured for LACP or cable | partner status in bonding proc |
| Traffic works until reboot | Config did not recreate the bond | unit files, udev, NM |
| One slave has rising errors | Cable, optics, or NIC | `ethtool -S` on the slave |
| Active slave never changes | miimon=0 or carrier detection broken | miimon, `dmesg` |

## Investigation Tips

- Always read `/proc/net/bonding/bond0` before you touch anything. The active slave and partner state are right there.
- Mode 1 is the safe choice when you cannot coordinate LACP with the network team.
- After a cable or optics change, confirm the new slave becomes active (mode 1) or joins the aggregator (mode 4).
- Bond-level `ethtool` is usually useless for error counters. Check the slaves.
- Document the mode and the switch config in the same ticket. They must match.

## Related Notes

- [[Bonds Bridges VLANs and ethtool]]
- [[NIC Offloads TSO GSO GRO]]
- [[systemd-networkd]]
- [[Softirqs and NAPI]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A bond that "randomly" dropped packets under backup load was mode 4 on the host and a static LAG on the switch. `/proc/net/bonding` showed the LACP partner down; we had been looking at application metrics for hours.
- I raised miimon from 100 to 1000 "to reduce CPU". Failover took a second and the application timeout was 800 ms. The change was reverted the same day.
