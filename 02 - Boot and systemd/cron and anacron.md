# cron and anacron

## Concept

cron runs scheduled jobs based on wall-clock time from crontabs. anacron runs jobs that must execute even if the machine was off at the scheduled time, typically for daily/weekly/monthly tasks on systems that are not always on.

On modern systemd systems, prefer [[systemd Timers]] for new work. cron and anacron remain for legacy scripts, user crontabs, and packages that still drop files in /etc/cron.d.

## Why it matters

- Jobs that “should have run overnight” often live in cron, not in a timer unit you checked.
- anacron explains why a daily job ran at 08:17 after a weekend outage instead of at 00:00.
- Mail from cron is the only notification for many old jobs; if local mail is broken the failure is silent.
- Double-running (cron + timer, or cron + anacron) is a common self-inflicted incident.

## Mental Model

```
crontab / /etc/cron.d / /etc/cron.{hourly,daily,weekly,monthly}
    → crond wakes at the minute
        → runs the command as the specified user
        → stdout/stderr mailed to the user (or MAILTO)

anacron (usually via /etc/anacrontab)
    → checks /var/spool/anacron timestamps
        → if the period has passed and the machine is up, runs the job
        → updates the timestamp only on success
```

crond does not care if the machine was down. anacron does.

## Key Commands

```bash
# List system and user crontabs
crontab -l
crontab -u appuser -l
ls -l /etc/cron.d /etc/cron.daily /etc/cron.hourly
cat /etc/crontab /etc/anacrontab

# What is currently scheduled
systemctl status crond cron 2>/dev/null || systemctl status cronie
journalctl -u crond -u cron -n 50 --no-pager

# anacron state
ls -l /var/spool/anacron
cat /var/spool/anacron/cron.daily
anacron -T          # test mode, show what would run
anacron -f -d       # force and debug (careful)

# Manually run a cron script the same way cron would
run-parts --test /etc/cron.daily
run-parts /etc/cron.daily
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Job never runs | crontab syntax, wrong user, cron not running | `crontab -l`, `systemctl status crond` |
| Job runs but no output | MAILTO empty, or local mail broken | `/var/mail`, `mailq`, [[Local Mail for Cron and Alerts]] |
| Job ran late after outage | anacron, not cron | `/var/spool/anacron` timestamps |
| Job runs twice | both cron and a systemd timer, or cron + anacron | `list-timers`, crontab, anacrontab |
| “Permission denied” only under cron | PATH difference, no env, relative path | add absolute paths; compare `env` |
| Job hangs | no timeout, waiting on NFS or lock | `ps`, `lsof`, add timeout in the script |
| anacron skips after failure | timestamp only updated on success | check exit code; fix script then remove stamp |

## Investigation Tips

- Always check both cron and systemd timers. `systemctl list-timers --all` and `crontab -l` plus `/etc/cron.*`.
- cron mail is the log. If the job is silent, fix local mail or add explicit logging before you debug the script.
- Environment is minimal. A command that works in your shell often fails under cron because PATH or variables are missing. Use absolute paths.
- For anacron, the timestamp file is the source of truth for “has this period’s job run”. Delete it only when you intentionally want a re-run.
- Prefer migrating important jobs to systemd timers so failures appear in `journalctl -u` and `systemctl --failed`.

## Related Notes

- [[systemd Timers]]
- [[Local Mail for Cron and Alerts]]
- [[systemctl Deep Dive]]
- [[journalctl Deep Dive]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A backup job that “worked when I ran it” failed every night because cron’s PATH did not include the directory of a helper script. Absolute paths and an explicit `env` dump in the script ended the mystery.
- After a three-day outage, anacron fired every daily job at 07:00 when the machine came up. The scripts were not idempotent. The timestamp files in `/var/spool/anacron` told the story.
