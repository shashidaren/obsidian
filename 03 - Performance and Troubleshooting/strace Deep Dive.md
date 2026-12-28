# strace Deep Dive

## Concept

`strace` attaches via `ptrace` and prints the system calls a process (and optionally its children) makes. It is a scalpel for “what is this process actually asking the kernel for?” — not a performance tool and not a substitute for application logs.

Use it when you already have a hypothesis: the process is blocked, returning an error the app swallowed, or doing something unexpected with files or sockets. Do not start an incident with a full `strace` of a production database.

## Why it matters

- `EAGAIN`, `ETIMEDOUT`, `ENOSPC`, `EMFILE` appear in the syscall return before the application turns them into a generic “connection failed” or silent retry.
- You can see the exact path, flags, and timeout the process used — often different from the config file you just read.
- A short, filtered trace on one PID usually costs less than guessing for an hour. An unfiltered, forever-running trace on a busy process can become the outage.

## Mental Model

```
process
  → syscall (open, read, connect, futex, …)
      → kernel
          → returns 0 or -errno
strace prints both sides, with timing if asked

-f     follow forks (new children)
-p PID attach to existing process (needs ptrace permission)
-e trace=network,file   only the calls you care about
-tt -T timestamp + time spent in each call
-c     summary of call counts and time (less noisy)
```

`ptrace_scope` (Yama) and container capabilities decide whether you can attach. A process that is already being traced (debugger, another strace) will refuse.

## Key Commands

```bash
# Short, filtered attach — preferred first step
timeout 15 strace -f -tt -T -e trace=network,file -p <PID> -o /tmp/strace.out
# or without -f if you only care about the main thread

# Summary only (low overhead relative to full trace)
timeout 20 strace -c -p <PID>

# From start (when you control the launch)
strace -f -tt -T -e trace=network,file,process -o /tmp/strace.out <cmd>

# Cap output size
strace -f -tt -T -e trace=network -p <PID> -o /tmp/strace.out 2>&1 | head -c 10M

# Check whether you are even allowed to attach
cat /proc/sys/kernel/yama/ptrace_scope
# 0 = classic, 1 = restricted (default on many distros), 2 = admin only, 3 = no attach
```

Common filters: `network`, `file`, `process`, `signal`, `desc`. Combine with commas. `-e trace=!futex,clock_gettime` drops noise.

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| `strace: attach: ptrace: Operation not permitted` | `ptrace_scope`, container, or already traced | `ptrace_scope`, `ls -l /proc/PID/status` (TracerPid) |
| Trace is huge and the process slowed | No filter, no timeout, busy process | `-e trace=…`, `timeout`, `-c` |
| `ETIMEDOUT` / `EAGAIN` on connect or read | Timeout, non-blocking, or backlog | look at the preceding `setsockopt` / `poll` |
| `ENOSPC` or `EDQUOT` | Disk or quota | `df`, `quota` — strace just confirmed the syscall |
| `EMFILE` | Process FD limit | `/proc/PID/limits`, [[File Descriptors]] |
| Nothing useful, only futex/clock | Wrong filter or the process is idle | drop the filter briefly or use `-c` |
| Child does the work, parent looks fine | Forgot `-f` | re-run with `-f` |
| Production DB latency spiked during trace | Overhead of unfiltered strace | stop it; use `-c` or a BPF tool next time |

## Investigation Tips

- Always put a `timeout` (or Ctrl-C quickly) and a filter. Full traces of busy processes fill disks and add latency.
- Prefer `-o file` over a terminal. The terminal itself can slow the traced process.
- `ETIMEDOUT` after a `poll` or `select` with a short timeout is the application’s own deadline, not a kernel bug.
- `EAGAIN` on a non-blocking socket is normal; the interesting part is whether the process retries or gives up.
- Never leave strace attached to a production database, JVM, or high-QPS service “just in case”. The ptrace stop/start tax is real.
- If `ptrace_scope=1` blocks you, `sudo` is usually enough; do not lower the sysctl on a production host to make one trace easier.
- After you have the errno, stop tracing and go to the layer that owns it (disk, network, limits). Strace rarely needs to run for minutes.

## Related Notes

- [[File Descriptors]]
- [[Processes and Threads]]
- [[High CPU Runbook]]
- [[sysctl and Resource Limits]]
- [[Troubleshooting Methodology]]
- [[perf and Flame Graphs]]
- [[perf Deep Dive]]
- [[procfs for Troubleshooting]]

## Personal Lessons Learned

- A “hung” Java process was blocked in `connect` to a decommissioned host with a 30 s timeout. Five seconds of filtered strace ended a two-hour “GC pause” theory.
- I once ran unfiltered strace on a production Postgres for “just a minute”. Query latency doubled and the on-call channel filled. Now the default is `timeout 10` + `-e trace=network,file` or I reach for a BPF tool instead.
