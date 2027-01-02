# auditd Practical Patterns

## Concept

Practical patterns for auditd: watches on sensitive paths, filtered syscall rules that do not fill the disk, keys so ausearch is usable, and the difference between a live `auditctl` change and a permanent file in `rules.d`.

Auditd is for evidence after the fact, not for interactive debugging. Over-broad rules are how boxes lose events and fill `/var`.

## Why it matters

- “Who wrote sshd_config?” is answered by a watch rule, not by journalctl.
- Compliance expects rules loaded and the log shipped off-box. A full disk or a stopped auditd means you have no record.
- `lost=` climbing means the backlog dropped events. You do not have the evidence you think you have.
- Live `auditctl` changes vanish on reboot unless they are written to `rules.d` and loaded with `augenrules`.

## Mental Model

```
syscall or inode watch
    → kernel audit netlink
        → auditd
            → /var/log/audit/audit.log
                → (optional) audisp → SIEM

-w path -p wa -k key
-a always,exit -S execve -F auid>=1000 -k user_exec
```

Prefer path watches over global execve. Filter out `auid=4294967295` (daemons). Ship the log off-box.

## Key Commands

```bash
systemctl status auditd --no-pager
auditctl -s                          # enabled, lost, backlog
auditctl -l                          # live rules

# After editing /etc/audit/rules.d/*.rules
augenrules --load
auditctl -l | wc -l

ausearch -ts recent -i
ausearch -ts today -k identity -i
ausearch -f /etc/passwd -i
ausearch -m avc -ts recent -i

# Disk and loss
ls -lh /var/log/audit/
grep -i lost /var/log/audit/audit.log | tail
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| ausearch empty | rule not loaded or wrong time window | `auditctl -l`; try `-ts recent` with no filters |
| /var filling | broad syscall rules | `ls -lh`; narrow with auid or path |
| lost= climbing | backlog too small or disk slow | `auditctl -s`; reduce rules |
| Rules vanish after reboot | live `auditctl` only | write to `rules.d`, `augenrules --load` |
| Cannot change rules | `-e 2` immutable | reboot to unlock |
| SELinux denials “missing” | auditd down | `systemctl is-active auditd` |

## Investigation Tips

- Start with a time window and a key. Unfiltered ausearch on a multi-gigabyte log wastes the first ten minutes.
- Watches on `/etc/passwd`, sudoers, sshd_config, authorized_keys, and cron drops are high value. Global execve is high cost.
- Watch the `lost` counter. Silent drops mean incomplete evidence.
- Ship the log off-box. Root can truncate the local file.
- Correlate with journalctl auth and last/lastb. Audit is one column of the timeline.
- Load new rule packs in staging first. Measure lost events and disk rate before production.
- For containers, decide whether you audit the host runtime or the orchestrator. Double-logging everything fills disks.

## Related Notes

- [[Auditd Deep Dive]]
- [[Auditing]]
- [[SELinux Deep Dive]]
- [[AIDE and Integrity Checking]]
- [[journalctl Deep Dive]]
- [[Logging Architecture]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- “Who changed sshd_config?” had nothing useful in journalctl. The watch rule had been removed because “audit was noisy.” One `-w` line would have named the uid.
- A copied execve rule on a CI runner filled `/var` in an afternoon and lost thousands of events. `auditctl -s` showed `lost` climbing the whole time. Keys plus auid filters fixed it.
- People searched for AVC denials in the journal on a host where auditd had failed after a full disk. SELinux was still enforcing; we just had no record.
