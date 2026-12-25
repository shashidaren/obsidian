# iptables-nft

## Concept

On modern distributions the `iptables` command is often a wrapper (`iptables-nft`) that translates rules into nftables. The legacy `iptables-legacy` binary still exists and talks to the old xtables kernel backend.

Mixing the two, or assuming `iptables -L` shows everything, produces rules that appear and disappear depending on which binary you run.

## Why it matters

- A rule added with `iptables` may be invisible to `nft list ruleset` or vice versa if the wrong backend is in use.
- firewalld, Docker, and Kubernetes each have opinions about which backend they own. Two managers writing to the same table is a common outage.
- `iptables-save` from the wrong binary produces a file that does not restore cleanly.
- Security reviews that only run `iptables -L` miss nftables rules (or the reverse).

## Mental Model

```
iptables          → iptables-nft (default) → nftables kernel
iptables-legacy   → xtables kernel
nft               → nftables kernel

update-alternatives or the iptables package selects which `iptables` you get.
```

`nft list ruleset` is the source of truth on an nftables system. `iptables-nft -L` is a translation of part of it.

## Key Commands

```bash
# Which binary?
iptables --version
update-alternatives --display iptables

# Full picture
nft list ruleset

# Legacy view (may be empty or partial)
iptables-legacy -L -n -v
iptables-nft -L -n -v

# Save/restore
nft list ruleset > /root/nft-backup.nft
iptables-save > /root/iptables-backup   # uses whichever iptables is default
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Rule added, `iptables -L` does not show it | Added via nft or other tool | `nft list ruleset` |
| Docker and firewalld fight | Both managing filter table | `nft list`, process list |
| Restore fails after reboot | Saved with wrong backend | which iptables, package |
| `iptables -L` empty but traffic is filtered | Pure nftables rules | `nft list ruleset` |
| Counters do not match between tools | Different backends or partial translation | compare both outputs |

## Investigation Tips

- Start with `nft list ruleset` on any system newer than ~2018. Then decide whether the iptables wrapper is even relevant.
- `update-alternatives --display iptables` shows whether you are on nft or legacy.
- Do not run both `iptables-legacy` and `iptables-nft` rules against the same traffic. Pick one backend.
- firewalld in nftables mode owns its own tables. Manual `iptables` rules may be ignored or flushed.
- When handing a host to another team, export `nft list ruleset` rather than `iptables-save`.

## Related Notes

- [[nftables Deep Dive]]
- [[firewalld Deep Dive]]
- [[Firewall and NAT]]
- [[br_netfilter]]
- [[systemd-networkd]]

## Personal Lessons Learned

- A security scan reported “no firewall”. `iptables -L` was empty because the host used nftables exclusively. `nft list ruleset` showed a default-deny policy. The scanner only knew the legacy command.
- Docker was started after firewalld. Docker inserted its own chains via iptables-nft and broke the firewalld zones. Stopping Docker and letting firewalld re-apply, then configuring Docker to use the firewalld backend, restored order.
