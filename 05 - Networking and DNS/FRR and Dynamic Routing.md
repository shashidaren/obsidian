# FRR and Dynamic Routing

## Concept

FRRouting (FRR) is a suite of routing protocol daemons (BGP, OSPF, IS-IS, etc.) that run on Linux and install routes into the kernel. `vtysh` is the combined CLI; each protocol also has its own daemon (`bgpd`, `ospfd`, …).

For most sysadmins FRR appears as "the thing that makes the anycast VIPs or the data-center fabric work." You rarely need to design a new protocol; you need to see why a route disappeared or why traffic is black-holed.

## Why it matters

- A missing route is an outage even when every interface is up and every service is running.
- BGP session flaps or OSPF adjacency loss often look like "the application is down" until someone checks the routing table.
- FRR and the kernel can disagree. `ip route` shows what the kernel will actually forward; `show ip route` in vtysh shows what FRR thinks it installed.
- A single bad prefix advertisement can black-hole traffic for everyone who accepts it. Prefix limits and filters exist for a reason.

## Mental Model

```
protocol daemon (bgpd / ospfd)
    → zebra (coordinates, talks to kernel)
    → kernel FIB (what `ip route` shows)

vtysh
    → unified CLI across daemons
    → show commands are usually safe
    → config changes are not
```

If the route is in FRR but not in the kernel, zebra or a filter is the problem. If it is in the kernel but traffic still fails, look at policy routing, firewalls, or the next hop being unreachable.

## Key Commands

```bash
# Service
systemctl status frr --no-pager
vtysh -c "show running-config"

# BGP
vtysh -c "show ip bgp summary"
vtysh -c "show ip bgp neighbors"
vtysh -c "show ip route bgp"

# OSPF
vtysh -c "show ip ospf neighbor"
vtysh -c "show ip ospf route"

# What the kernel actually has
ip route show
ip route get 10.1.2.3

# Logs
journalctl -u frr -S -30m --no-pager
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| BGP session Idle / Active | TCP/179 blocked, wrong peer IP, TTL, or password | `show ip bgp summary`, `ss -tnp | grep 179`, firewall |
| Adjacency stuck in Init / 2-Way | OSPF hello mismatch, area, auth, MTU | `show ip ospf neighbor`, interface MTU |
| Route in vtysh, missing from `ip route` | zebra not running, or route-map / filter | `show ip route`, zebra logs |
| Route flapping | Unstable link, CPU, or next-hop recursion | `show ip bgp`, interface errors, CPU |
| Traffic black-holed after change | Wrong next-hop or more-specific prefix | `ip route get`, traceroute, prefix-lists |
| FRR started but no routes | Config not loaded, or daemon disabled in `/etc/frr/daemons` | `vtysh -c "show running"`, daemons file |
| High CPU in bgpd | Full table + weak filters or a route leak | `show ip bgp summary`, prefix counts |

## Investigation Tips

- Compare `vtysh` and `ip route` early. Disagreement means the problem is inside FRR's installation path, not the protocol itself.
- For BGP, `show ip bgp summary` tells you session state and prefix counts in one screen. A session that is Established with 0 prefixes is still a problem.
- MTU mismatches are a classic OSPF adjacency killer. If one side is 9000 and the other is 1500, they will never reach Full.
- Changes to FRR config are live. There is no "commit and rollback" like some network OSes unless you have built that yourself. Keep the previous config.
- When traffic fails, `ip route get <dest>` from the affected host shows the actual next hop the kernel chose. Then verify that next hop is reachable and not firewalled.
- After a network change, watch for a few minutes. Some failures appear only after the hold timer or the next SPF run.

## Related Notes

- [[Routing]]
- [[Policy Based Routing]]
- [[ip route Deep Dive]]
- [[BFD and Fast Failure Detection]]
- [[Troubleshooting Methodology]]
- [[TCP IP Troubleshooting Model]]

## Personal Lessons Learned

- An anycast VIP disappeared for eight minutes. BGP was Established but the prefix count on one peer dropped to zero after a filter change. `show ip bgp summary` would have shown it immediately; we spent the time in application logs.
- OSPF neighbors refused to come up after a NIC firmware update changed the effective MTU. The hello packets were being dropped as giants. Matching MTU on both sides fixed it; no protocol debug was required.
- A route-map typo sent a more-specific prefix to the rest of the fabric and black-holed a /24. The prefix-limit on the peer would have rejected it. We added the limit the same day.
