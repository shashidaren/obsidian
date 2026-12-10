# systemd-run for One-Off Tasks

## Concept

`systemd-run` creates a transient unit (service or scope) that runs a command under systemd’s supervision, resource controls, and logging without writing a unit file. It is the right tool for “run this once with limits and journal capture” during an incident or a maintenance window.

The unit disappears when the process exits unless you ask it to linger.

## Why it matters

- Ad-hoc `nohup` or `screen` processes are invisible to `systemctl`, have no resource limits, and their output is easy to lose.
- Transient units appear in the journal, respect `MemoryMax` / `CPUQuota`, and can be stopped cleanly.
- Useful for one-off backups, data migrations, or diagnostic commands that must not be allowed to OOM the host.
- Avoids the temptation to leave a permanent unit file for a job that runs once.

## Mental Model

```
systemd-run [options] -- command args
    → creates a transient .service (or .scope)
    → starts it immediately
    → stdout/stderr go to the journal
    → unit is cleaned up on exit (unless --remain-after-exit)
```

You can also create a scope around an existing PID.

## Key Commands

```bash
# Run with memory and CPU limits, log to journal
systemd-run --unit=migration --collect \
  -p MemoryMax=2G -p CPUQuota=50% \
  -- /usr/local/bin/migrate --batch

# Check it
systemctl status migration
journalctl -u migration -f

# Stop cleanly
systemctl stop migration

# Scope around an already-running PID
systemd-run --scope -p MemoryMax=1G --pid=<PID>

# Remain so you can inspect after exit
systemd-run --remain-after-exit --unit=once -- /bin/true
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Unit vanishes immediately, no output | Command failed fast; check journal | `journalctl -u <unit>` |
| “Unit already exists” | Previous transient not collected | `systemctl reset-failed`, `--collect` |
| Limits ignored | Property syntax wrong or not supported on the slice | `systemctl show` |
| No journal entries | Stdout not captured (rare) or wrong unit name | `journalctl -u` |

## Investigation Tips

- Always give an explicit `--unit=` name so you can find it later.
- `--collect` removes the unit after it finishes so it does not clutter `systemctl list-units`.
- Resource properties are the same as in a unit file (`MemoryMax`, `CPUQuota`, `IOWeight`, etc.).
- For long jobs, consider a real timer + service instead of a transient unit you might forget.
- Transient units still honour `Delegate=` and cgroup v2; they are not a bypass of system limits.

## Related Notes

- [[systemd-run and Transient Units]]
- [[systemctl Deep Dive]]
- [[cgroups v2 Deep Dive]]
- [[journalctl Deep Dive]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A one-off `rsync` of a large tree was started with `nohup`. It later filled memory and was hard to find among other processes. The same job under `systemd-run -p MemoryMax=4G` stayed visible, logged its progress, and could be stopped with `systemctl stop` without hunting PIDs.
- Using `--remain-after-exit` on a quick diagnostic let me `systemctl status` it after it finished and copy the exact command line from the unit properties into the ticket.
