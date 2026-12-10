# XFS Project Quotas

## Concept

XFS project quotas limit disk usage by a numeric project ID that you assign to a directory tree, independent of the owning UID/GID. They are useful for multi-tenant directories, build caches, or per-application data areas on a shared filesystem.

Unlike user/group quotas, the limit follows the directory even if files are created by different users.

## Why it matters

- A single runaway process or misbehaving container can fill a shared XFS volume and take down unrelated services.
- User quotas do not help when many UIDs write into the same tree (CI artifacts, uploads, logs).
- Project quotas give a hard ceiling you can monitor and alert on before the filesystem hits 100%.
- They survive `chown` and are enforced by the filesystem, not by the application.

## Mental Model

```
/etc/projects          # project name → ID
/etc/projid            # ID → name
xfs_quota -x -c 'project -s <name>' <mount>
    → assigns the project ID to the directory tree
xfs_quota -x -c 'limit -p bhard=10g <name>' <mount>
    → hard block limit
```

The project ID is stored in the inode. New files created under the tree inherit it.

## Key Commands

```bash
# Enable on mount (or in fstab)
mount -o pquota /dev/... /data
# or xfs_quota -x -c 'enable -p' /data

# Define
echo "10:/data/tenantA" >> /etc/projects
echo "tenantA:10" >> /etc/projid

# Assign and limit
xfs_quota -x -c 'project -s tenantA' /data
xfs_quota -x -c 'limit -p bhard=20g tenantA' /data

# Report
xfs_quota -x -c 'report -p -h' /data
xfs_quota -x -c 'df -h' /data
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Writes fail with EDQUOT under one tree only | Project hard limit hit | `xfs_quota report -p` |
| Quota not enforced on new files | project -s not run, or mount without pquota | `xfs_quota`, mount options |
| `xfs_quota: command not found` or “not enabled” | xfsprogs missing or quota not on | package, mount flags |
| Limit seems ignored after reboot | /etc/projects not applied at boot | systemd unit or fstab + script |

## Investigation Tips

- `df` shows the whole filesystem; only `xfs_quota report -p` shows per-project usage.
- A directory can belong to only one project. Nested projects need careful planning.
- Soft limits warn; hard limits fail the write. Alert on soft or on percentage of hard.
- After enabling, existing files need `project -s` (or a recursive set) to be counted.
- Test with a small limit and `dd` before relying on it in production.

## Related Notes

- [[Project Quotas and xfs_quota]]
- [[Disk Quotas]]
- [[XFS Repair and Metadata]]
- [[Disk Full Runbook]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A CI cache directory on a shared XFS volume filled the disk every night. User quotas did nothing because the agent ran as many UIDs. A 50 GB project quota on the cache tree stopped the outages; the job started failing fast with a clear EDQUOT instead of taking the host down.
- Forgetting `project -s` after creating the directory meant the first week of files were unaccounted. A one-time recursive assign fixed the accounting.
