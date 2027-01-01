# journald Forwarding to rsyslog

## Concept

journald can forward every message it receives to a traditional syslog daemon (rsyslog, syslog-ng) via the syslog socket or via imjournal. The forward is one-way for the purpose of central shipping; journald remains the local store unless you also configure persistent journal.

Two common patterns:

- `ForwardToSyslog=yes` — journald writes to `/run/systemd/journal/syslog` and rsyslog’s imuxsock or imjournal reads it.
- rsyslog `imjournal` module reads the journal directly (better structured data, more CPU).

## Why it matters

- Many existing log pipelines, SIEM agents, and compliance tools still expect syslog.
- Forwarding without rate limits or queue protection turns a bursty service into a disk-full or rsyslog-OOM incident.
- Losing the forward (socket missing, rsyslog down) is silent unless you alert on it; local journal still has the data.
- Structured fields (`_PID`, `SYSLOG_IDENTIFIER`, custom fields) are preserved better with imjournal than with the plain syslog socket.

## Mental Model

```
application / service
    → journald (local ring or persistent)
    → (optional) forward to /run/systemd/journal/syslog
         or rsyslog imjournal tail
    → rsyslog rules → file / remote / omfwd
```

`ForwardToSyslog=` only controls the socket path. It does not configure what rsyslog does with the messages.

## Key Commands

```bash
# Is forwarding enabled?
grep -E 'ForwardTo|Storage|RateLimit' /etc/systemd/journald.conf /etc/systemd/journald.conf.d/*
systemctl show systemd-journald -p ForwardToSyslog

# Socket present?
ls -l /run/systemd/journal/syslog

# rsyslog side
rsyslogd -N1          # config check
journalctl -u rsyslog --since '1 hour ago'
# imjournal stats
rsyslogd -d 2>&1 | head   # or impstats if configured

# Prove a message made it
logger -t testfwd "forward check $$"
journalctl -t testfwd --since '1 min ago'
# then check the rsyslog destination file or remote
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Local journal has it, remote/file does not | Forward disabled or rsyslog rule miss | `ForwardToSyslog`, rsyslog rules, socket |
| rsyslog CPU or memory high | imjournal with no rate limit on a chatty unit | journald RateLimit, rsyslog queue |
| Messages duplicated | Both imuxsock and imjournal active | rsyslog config |
| Forward stops after journald restart | Socket not recreated or rsyslog not restarted | `ls` the socket, restart rsyslog |
| Structured data lost | Using plain syslog socket instead of imjournal | rsyslog input module |
| Disk fills on the rsyslog host | No size limit / rotation on the destination | logrotate, omfile params |

## Investigation Tips

- Confirm the socket exists and that rsyslog is the process holding it (`lsof` or `ss` on the path).
- A message that appears in `journalctl` but not in the rsyslog destination is a ruleset or input-module problem, not a journald problem.
- Rate-limit journald (`RateLimitIntervalSec`, `RateLimitBurst`) before you rate-limit rsyslog if a single unit is flooding.
- imjournal is more accurate for metadata but more expensive. On a very busy host the socket forward is lighter.
- After changing `journald.conf`, restart `systemd-journald`. After changing rsyslog, restart rsyslog. Order matters if you are testing the socket.

## Related Notes

- [[journald and Persistent Storage]]
- [[journald Rate Limiting]]
- [[rsyslog Deep Dive]]
- [[Logging Architecture]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A SIEM stopped receiving logs after a journald upgrade changed the default socket permissions. Local `journalctl` was fine. The rsyslog process could no longer open `/run/systemd/journal/syslog`. A one-line socket config fix and a restart restored the forward.
- We enabled imjournal on every host without a queue size limit. A debug-enabled application filled the journal and rsyslog’s memory queue until the OOM killer chose rsyslog. Rate limits on both sides and a disk-assisted queue prevented the repeat.
