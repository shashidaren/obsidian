# bpftrace Practical Patterns

## Concept

bpftrace one-liners and short scripts answer “how often, how long, with what arguments” without stopping the process or writing C. They compile to eBPF, run the filter in the kernel, and only ship matching events or aggregates.

Use them when strace is too heavy, a BCC tool does not exist for the exact question, and you need a histogram or a count more than a full packet or syscall trace.

## Why it matters

- A single hot function traced without a filter can raise CPU 10–20 % on a busy host. The filter is not optional.
- Histograms stay in the kernel; printing every event fills the terminal and the journal.
- Tracepoints survive kernel upgrades; kprobe names do not. Prefer them.
- A script left attached over a weekend can exhaust map memory or fill logs.

## Mental Model

```
bpftrace -e 'probe /filter/ { action }'
    → attach
    → filter in kernel
    → action (printf, count, hist, stack) only on matches
    → maps stay bounded if you use them correctly
```

Always filter by `comm`, `pid`, or a path. Prefer `hist()` over `printf` for latency. Bound the run time.

## Key Commands

```bash
# What probes exist
bpftrace -l 'tracepoint:syscalls:*open*'
bpftrace -l 'kprobe:vfs_*'

# Open paths for one process
bpftrace -e 'tracepoint:syscalls:sys_enter_openat /comm == "nginx"/ { printf("%s\n", str(args->filename)); }'

# Block I/O latency histogram
bpftrace -e 'tracepoint:block:block_rq_complete { @us = hist(args->nr_sector * 512); }'

# Count syscalls by process
bpftrace -e 'tracepoint:raw_syscalls:sys_enter { @[comm] = count(); }'

# Stack on a rare error
bpftrace -e 'kprobe:tcp_v4_connect /retval < 0/ { printf("%d\n", retval); }'
```

Save longer scripts as `.bt` files in the ticket so the next person can re-run them.

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Verifier error | Unbounded map, loop, or bad helper | simplify; drop maps; check kernel |
| No output | Wrong probe or filter never true | drop filter; `bpftrace -l` |
| CPU spike | No filter on hot path | add `/comm == "nginx"/` |
| Permission denied | missing CAP_BPF / CAP_SYS_ADMIN | run as root |
| Map full / lost events | too many keys or long run | bound time; use count/hist |
| Script breaks after kernel update | kprobe name changed | switch to tracepoint |

## Investigation Tips

- Start with a tracepoint if one exists. Fall back to kprobe only when you must.
- Filter first, then add the action. Confirm the filter with a simple `printf` before building a histogram.
- `hist()` is the right answer for “what is the distribution.” Printing every event is how you hide the signal.
- Run for seconds or a few minutes, not hours. Kill it when you have the number.
- If the one-liner grows past a few lines, move it to a file. Future-you will thank you during the post-incident review.
- Test on a non-production host if you are attaching to `tcp_sendmsg`, `vfs_write`, or anything else that fires constantly.
- bpftrace will not give you a flame graph. Use [[perf and Flame Graphs]] for on-CPU time.

## Related Notes

- [[bpftrace]]
- [[bcc and eBPF Tools]]
- [[eBPF Deep Dive]]
- [[strace Deep Dive]]
- [[perf and Flame Graphs]]
- [[Performance Investigation Framework]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A biolatency histogram showed 99th-percentile reads at 80 ms while iostat average looked fine. One LUN was saturated. The histogram ended the “average is OK” argument.
- Attaching to `vfs_read` with no filter raised CPU 15 % on a web server. Adding `/comm == "nginx"/` dropped the overhead to noise.
- A verifier rejection on a map that looked correct was fixed by removing the map and using a single `printf`. The simple version answered the ticket.
