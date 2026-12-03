# Quota Operations Deep Dive

## Concept

Building on basic quotas, this covers operational procedures for enabling, monitoring, adjusting, and troubleshooting disk quotas in production, including recovery from inconsistent state and integration with monitoring.

## Why it matters

- Quotas prevent one tenant or user from taking down shared storage.
- Misconfigured quotas cause mysterious "disk full" for some users while others are fine.
- During incidents, knowing how to temporarily raise or disable without full outage is critical.
- XFS project quotas are common in container and multi-tenant setups.

## Mental Model

```
Enable on mount → initialize accounting → set limits → monitor usage → enforce

Inconsistent accounting after crash requires quotacheck (careful with live systems).
```

## Key Commands

```bash
# Check status
quotaon -p /home
repquota -augs

# XFS specific
xfs_quota -x -c 'print' /data
xfs_quota -x -c 'limit -p bsoft=10g bhard=12g projectid' /data

# Temporary raise during incident
setquota -u user 2000000 2500000 0 0 /home

# Rebuild (offline preferred)
quotacheck -cugm /home
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| EDQUOT but space free | Hard limit hit | `quota -u` |
| Quotas not applying after reboot | fstab option missing or quotaon failed | `findmnt`, journal |
| Accounting drift | Crash without sync | `quotacheck` |
| Project quota not working | Directory not assigned | `xfs_quota project` |
| Soft limit ignored | Grace not expired | `repquota` |

## Investigation Tips

- Always check `quota` for the specific user before assuming filesystem full.
- For live systems, prefer `xfs_quota` report over full quotacheck.
- Alert on approaching soft limits.
- Document the project ID mappings for XFS.
- When raising limits, do it temporarily and clean up the excess data.

## Related Notes

- [[Disk Quotas]]
- [[Project Quotas and xfs_quota]]
- [[Disk Full Runbook]]
- [[XFS Operations]]
- [[ext4 Operations]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A CI system hit quotas every night; raising them permanently just delayed the cleanup. We added a cleanup job and soft-limit alerts.
- After a crash, quotas were off until we ran quotacheck; the service had been writing freely for hours.
