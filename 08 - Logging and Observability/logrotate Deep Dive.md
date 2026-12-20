# logrotate Deep Dive

## Concept

`logrotate` renames, compresses, and deletes old log files according to rules in `/etc/logrotate.conf` and `/etc/logrotate.d/*`. It is usually started by cron or a systemd timer. It does not watch files in real time; it runs periodically and acts on whatever matches its rules at that moment.

It is the reason `/var/log` does not fill the disk under normal conditions. When it is misconfigured or not running, disk-full incidents follow.

## Why it matters

- A full `/var` stops new logs, which hides the reason `/var` filled.
- Applications that keep a file handle open after rename need a postrotate signal (or `copytruncate`) or they keep writing to the deleted inode.
- Wrong `size` / `rotate` / `maxage` settings either waste disk or delete evidence you needed for an incident.
- Containers and journald have their own retention; logrotate only covers the classic files you point it at.

If you cannot say which process will still be writing after logrotate runs, you will eventually lose logs or fill the disk.

## Mental Model

```
cron / systemd timer
    →  logrotate
        →  match files in config
            →  rename (log → log.1)
                →  compress, delete old
                    →  postrotate script (signal the daemon)
```

Two strategies for open files:

- **rename + signal** — the daemon closes and reopens (or receives SIGHUP). Clean, preferred.
- **copytruncate** — copy then truncate in place. Works when you cannot signal, but races and can lose a few lines.

`missingok`, `notifempty`, `delaycompress`, and `sharedscripts` are the knobs that prevent the common foot-guns.

## Key Commands

```bash
# What would it do right now? (dry-run)
logrotate -d /etc/logrotate.conf

# Force a run (incident or test)
logrotate -f /etc/logrotate.conf

# Status of last run
cat /var/lib/logrotate/status

# Which timer or cron invokes it?
systemctl list-timers | grep -i logrotate
ls /etc/cron.daily/logrotate 2>/dev/null

# Config that applies to a file
grep -l '/var/log/myapp' /etc/logrotate.d/* /etc/logrotate.conf

# Disk pressure from logs
du -sh /var/log/* | sort -h | tail
ls -lh /var/log/myapp.log*
```

Example stanza:

```
/var/log/myapp/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    sharedscripts
    postrotate
        systemctl kill -s HUP myapp.service 2>/dev/null || true
    endscript
}
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| `/var` full of logs | logrotate not running, or rule missing | timer/cron, `logrotate -d`, status file |
| Log file grows forever after “rotation” | Daemon still writing to old inode | `lsof` on the log, postrotate signal |
| Rotated logs disappear too fast | `rotate` or `maxage` too small | config stanza |
| `copytruncate` loses lines or corrupts | Race with active writer | Prefer signal if possible |
| Permission denied on rotate | Wrong user or path | config, directory perms |
| Works in dry-run, fails for real | Script in postrotate fails | run with `-v`, check script |
| Journal and files disagree | Only one path is rotated | journald limits vs logrotate |
| Container logs not rotated | logrotate not watching the volume | agent or runtime config |

## Investigation Tips

- `logrotate -d` first. It shows which files match and what it would do without touching them.
- After a force run, confirm the daemon reopened the file (`lsof` or `ls -l /proc/PID/fd`). If the inode number did not change, the signal did nothing.
- `delaycompress` keeps the previous file uncompressed for one cycle. Useful when you need to grep yesterday’s log quickly.
- `sharedscripts` runs the postrotate once even if multiple files matched. Use it when the signal is expensive.
- Status file `/var/lib/logrotate/status` tells you the last time each file was considered. A missing entry means the rule never matched.
- Disk-full tickets that involve `/var/log` should include “why did logrotate not prevent this?” as a required question.

## Related Notes

- [[Logging Architecture]]
- [[journalctl Deep Dive]]
- [[rsyslog Deep Dive]]
- [[Disk Full Runbook]]
- [[cron and anacron]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- An application kept writing to `app.log.1` after rotation because the postrotate sent SIGHUP to the wrong PID. `lsof` showed the deleted inode still open. Fixing the signal stopped the disk fill.
- `copytruncate` on a busy log produced a truncated line that broke a downstream parser. We switched to a proper reopen and the problem vanished.
- The status file showed that a custom rule had not run in weeks because the path in the config no longer matched the actual log location after a deploy. Dry-run would have caught it.
