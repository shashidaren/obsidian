# nftables Practical Patterns

## Concept

Practical patterns for nftables that survive reboot, work with firewalld or Docker, and do not require flushing the entire ruleset. Focus on temporary diagnostic rules, sets for dynamic lists, counters so you can see hits, and the difference between a live `nft` change and a permanent file.

## Why it matters

- A rule added with `nft` and never written to disk vanishes on the next firewalld reload or reboot.
- Flushing a table owned by Docker or Kubernetes removes published ports until the engine restarts.
- Sets scale better than one rule per address. A shell loop that adds hundreds of rules becomes slow and unreadable.
- Counters tell you whether the rule is actually matching. Zero hits usually mean wrong chain, wrong interface, or the packet never arrived.

## Mental Model

```
live ruleset (nft list ruleset)   ← what the kernel enforces
    ↑
permanent store
  /etc/nftables.conf          or
  firewalld zones / rich rules
  Docker/CNI generated chains
```

Add a counter on every temporary rule. Delete by handle, not by guessing the rule text. Prefer an `inet` table so IPv4 and IPv6 stay together.

## Key Commands

```bash
# What is loaded right now
nft list ruleset
nft -a list ruleset          # handles for delete

# Temporary accept with counter (lost on reload)
nft add rule inet filter input tcp dport 8443 counter accept

# Delete by handle
nft delete rule inet filter input handle 42

# Set for a dynamic list
nft add set inet filter allowed_ips { type ipv4_addr; }
nft add element inet filter allowed_ips { 10.0.0.5, 10.0.0.6 }
nft add rule inet filter input ip saddr @allowed_ips counter accept

# Persist a file
nft -f /etc/nftables.conf
systemctl restart nftables

# Watch hits while you reproduce
nft monitor
```

On a firewalld host use `firewall-cmd --permanent` for changes that must survive. Direct `nft` edits are overwritten.

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Rule gone after reboot | never written to file or firewalld | `systemctl status nftables`, permanent store |
| Port open in nft, still timeout | higher-priority chain or cloud SG | hook priority, tcpdump, provider console |
| IPv6 still blocked | rule only in `ip` family | `nft list table inet filter` |
| Counter stays at 0 | wrong chain or interface | `-a` list, interface name, tcpdump |
| Docker ports vanish | flushed a table you did not own | restart dockerd / kubelet |
| Rule “ignored” | policy drop later in the chain | list with handles, order matters |

## Investigation Tips

- `nft list ruleset` first. Grep for the port or address you care about.
- Confirm the packet reaches the host with tcpdump before you add a rule. No SYN means the drop is upstream.
- Put a counter on the rule you just added. Zero after a reproduce means the packet never hit that chain.
- On firewalld, change the zone or rich rule, then reload. Do not fight the generated chains.
- Sets are the right tool for “allow these ten IPs for an hour.” A loop of individual rules is not.
- Always have console or out-of-band access before you change an input policy to drop.
- `nft monitor` is chatty. Stop it when you have the answer.

## Related Notes

- [[nftables Deep Dive]]
- [[nftables Sets and Verdict Maps]]
- [[firewalld Deep Dive]]
- [[Firewall and NAT]]
- [[tcpdump Deep Dive]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A temporary accept rule worked until the next firewalld reload. The permanent change belonged in a rich rule, not a one-off `nft` command.
- Flushing the filter table to “start clean” removed Docker’s published ports. Restarting the daemon restored them. Now I only flush chains I created.
- A counter that stayed at zero was an interface name mismatch (`eth0` vs `ens3`). The rule was correct; the packet never entered the chain.
