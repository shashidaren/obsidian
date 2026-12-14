# ss Deep Dive

## Concept

`ss` (socket statistics) reads kernel socket tables and prints them. It replaces most uses of `netstat`. It is fast, can filter by state, and shows internal TCP info (cwnd, rtt, timer) that `netstat` never did.

It does not capture packets. It shows the sockets that exist right now.

## Why it matters

- “Too many connections” is a number until `ss` shows you which state they are in and which process owns them.
- A keepalive timer, a zero window, or a long `retrans` timer is visible in `ss -i` and invisible in most application logs.
- Finding the PID that owns a port is one flag (`-p`) instead of a cross-reference with `/proc`.

## Mental Model

```
ss -tlnp          listening TCP + process
ss -tanp          all TCP (listening + established) + process
ss -ulnp          UDP listeners
ss -tino state established
                  established TCP with internal info and timers

States you will actually see:
LISTEN, ESTAB, TIME-WAIT, CLOSE-WAIT, SYN-SENT, FIN-WAIT-1/2
```

`-i` adds TCP internals: cwnd, rtt, retransmits, the timer that is running (keepalive, retransmit, time-wait).

## Key Commands

```bash
# Who is listening, and which PID
ss -tlnp
ss -ulnp

# Established connections with timers and internals
ss -tino state established

# Only connections to a port
ss -tnp dst :5432
ss -tnp src :443

# Summary counts
ss -s

# Memory used by sockets
ss -tm

# Filter a specific process (after you have the PID)
ss -tnp | grep "pid=$PID"
```

Useful filters:

```bash
ss -t state time-wait | wc -l
ss -t state close-wait
ss -tino | grep -E 'timer:(keepalive|on|persist)'
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| `ss` shows nothing for a port the app “owns” | Wrong namespace, or you are not root | `ip netns`, `sudo ss` |
| Thousands of TIME-WAIT | Short connections, no reuse | `ss -s`, `tcp_tw_reuse` |
| CLOSE-WAIT growing | Application not closing after peer FIN | `ss -t state close-wait -p` |
| `timer:(keepalive` never appears | Socket did not set SO_KEEPALIVE | `ss -tino`, application code / sysctl |
| High retrans on one peer | Loss or a middlebox | `ss -ti` rtt/retrans, then tcpdump |
| PID column empty | No `-p`, or permission | `ss -p`, root |
| Numbers disagree with the app metric | App counts pools, kernel counts sockets | `ss -s` vs app admin |

## Investigation Tips

- Start with `ss -s` for the shape (how many ESTAB, TIME-WAIT, etc.), then filter.
- `-p` requires root or CAP_NET_ADMIN to see other users’ processes. Without it you only see your own.
- `ss -tino` on a busy host is still cheap compared with `strace` or a packet capture. Use it before you reach for tcpdump.
- TIME-WAIT is usually normal. CLOSE-WAIT is almost always an application bug (peer closed, local app did not).
- In a container, `ss` inside the netns sees the container’s sockets. On the host you see the veth or the host ports, not the container’s private listeners, unless you enter the namespace.
- Match the local address and port from `ss` to the packet capture filter so you do not capture the whole host.

## Related Notes

- [[TCP IP Troubleshooting Model]]
- [[TCP Keepalives and Socket Timeouts]]
- [[nf_conntrack and Connection Tracking]]
- [[File Descriptors]]
- [[Connection Exhaustion]]
- [[ip Deep Dive]]

## Personal Lessons Learned

- A “connection leak” alert was 12k TIME-WAIT sockets from a health-check script that opened a new TCP connection every second and never reused. `ss -s` made it obvious in one line. The fix was the script, not the kernel.
- CLOSE-WAIT climbing on a Java service after a dependency started closing idle connections. The app pool was not configured to detect the half-close. `ss -tp state close-wait` named the PID; the thread dump named the stuck pool.
