# nftables Sets and Verdict Maps

## Concept

nftables sets are indexed collections (addresses, ports, interfaces, …) that rules can match against in O(1) or O(log n) instead of a long chain of individual rules. Verdict maps go further: the set element itself carries the verdict (accept, drop, jump, …).

They replace the classic iptables “hundreds of `-A` lines” pattern and are the practical way to do large allow/deny lists, dynamic blacklists, or per-port policy.

## Why it matters

- A linear chain of 500 rules is measurable latency under packet rate. A set is not.
- Dynamic updates (fail2ban, orchestration, threat feeds) are cheap with sets and expensive with rule reloads.
- Verdict maps let you express “this IP → drop, that IP → accept” without a rule per entry.
- Mis-sized or expired sets are a common source of “why is this host suddenly blocked” incidents.

## Mental Model

```
packet hits rule
    → match against set (or verdict map)
    → set lookup (hash or rbtree)
    → if element exists → apply the element’s verdict or continue
    → else fall through

set types you actually use
    ipv4_addr / ipv6_addr
    inet_service (ports)
    ifname
    timeout + flags interval,timeout for dynamic
```

Elements can have timeouts. A timeout of 0 means permanent until deleted.

## Key Commands

```bash
# List sets and their elements
nft list sets
nft list set inet filter blocklist

# Add / delete (runtime, does not survive reboot unless you also write the ruleset)
nft add element inet filter blocklist { 203.0.113.5 }
nft delete element inet filter blocklist { 203.0.113.5 }

# Verdict map example (in a ruleset file)
# map block_map {
#   type ipv4_addr : verdict
#   elements = { 203.0.113.5 : drop, 198.51.100.10 : accept }
# }
# ip saddr vmap @block_map

nft list ruleset | grep -A 20 'map '
```

Persist by putting the set definition and the rule that uses it in `/etc/nftables.conf` (or the distro equivalent) and `nft -f`.

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Rule never matches expected IP | Element missing or wrong set | `nft list set …` |
| Block works then disappears | Timeout expired | set timeout, element flags |
| High CPU in softirq on busy host | Linear chain instead of set | `nft list ruleset`, rule count |
| `nft add element` fails | Set type mismatch or full | set definition, dmesg |
| Change vanished after reboot | Only runtime update, no ruleset file | `/etc/nftables.conf` |
| Verdict map drops legitimate traffic | Stale element or wrong key | list the map, compare to source of truth |

## Investigation Tips

- Always `nft list set` the exact set the rule references. Names are easy to typo across tables.
- For dynamic sets (fail2ban, etc.), confirm the timeout and that the inserter is still running. An empty set after a restart is a common surprise.
- `nft monitor` shows rule and set changes in real time — useful when another process is modifying the ruleset.
- Interval sets (`flags interval`) are for CIDR ranges; plain hash sets are for individual addresses. Mixing them up produces silent misses.
- Test with a packet that should hit and one that should miss before you declare the set “working”.

## Related Notes

- [[nftables Deep Dive]]
- [[Firewall and NAT]]
- [[fail2ban Operations]]
- [[nf_conntrack and Connection Tracking]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A “firewall change” that was supposed to be a 10-line addition became a 400-line chain because nobody used a set. Packet rate later made the chain visible in `perf`. Converting to a set removed the CPU and made the next update a one-liner.
- fail2ban was inserting into a set with a 1-hour timeout. After a config reload the set was recreated empty and the bans vanished until the next attack. The ruleset file now owns the set definition; fail2ban only adds elements.
