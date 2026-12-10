# TCP Keepalives and Socket Timeouts

## Concept

TCP keepalives and socket timeouts detect dead peers and abandoned connections without waiting for the full retransmission timeout. Keepalives are optional probes after a connection has been idle. Application-level timeouts and kernel `tcp_keepalive_*` / `tcp_retries` are separate knobs.

A connection that looks established in `ss` can be half-dead if the peer vanished and no probe or timeout fired.

## Why it matters

- Load balancers and reverse proxies leave ESTABLISHED sockets when a backend dies mid-request. Without keepalives or idle timeouts the local side holds FDs and memory until the user retries.
- Database connection pools and long-lived RPC channels accumulate “zombie” sockets after a network partition. The next use hangs or returns a stale error.
- `CLOSE-WAIT` piles are usually app bugs; keepalive-related `ESTAB` piles are usually missing idle timeout or dead peer detection.
- Cloud security groups and NAT gateways drop idle connections. The local kernel still thinks the socket is fine until a probe fails.

## Mental Model

```
idle connection
    → tcp_keepalive_time (default 2h) of silence
    → probe every tcp_keepalive_intvl (75s)
    → after tcp_keepalive_probes (9) failures → reset

Application sets SO_KEEPALIVE (or the service enables it)
Kernel does the probes; app sees ETIMEDOUT / ECONNRESET on next use

Separate from:
- TCP retransmit timeout (data in flight)
- application read/write timeouts
- LB idle timeout (often 60s–5min)
```

Enable keepalives per-socket or via sysctl for all. Most services should set their own idle timeout shorter than any middlebox.

## Key Commands

```bash
# Current kernel defaults
sysctl net.ipv4.tcp_keepalive_time net.ipv4.tcp_keepalive_intvl net.ipv4.tcp_keepalive_probes

# See sockets with keepalive enabled and timers
ss -tanpo | grep -E 'keepalive|timer'
ss -ti | grep -A2 ESTAB | grep -E 'timer|retrans|keepalive'

# Per-process
ss -tnp | grep <pid>

# Application config examples
# nginx: keepalive_timeout, proxy_read_timeout
# postgres: tcp_keepalives_idle / interval / count
# java: -Dsun.net.client.defaultConnectTimeout etc.
```

Typical safe values for a service behind an LB that idles at 300s:

```
net.ipv4.tcp_keepalive_time = 60
net.ipv4.tcp_keepalive_intvl = 10
net.ipv4.tcp_keepalive_probes = 6
```

Plus an application idle timeout shorter than the LB.

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| ESTAB sockets grow after backend outage | No keepalive, no idle timeout | `ss -tn state established`, app config |
| Next request after long idle hangs then fails | Middlebox dropped the conn; no probe yet | `ss -ti` timer, LB idle setting |
| Frequent ECONNRESET on long-lived clients | Keepalive probes too aggressive or firewall drops them | tcpdump on  the keepalive packets |
| CLOSE-WAIT still piles | App not calling close() after peer FIN; keepalives do not fix this | strace / lsof on the PID |
| High FD count, low CPU | Idle connections never reaped | `ss -s`, `lsof -p` |

## Investigation Tips

- `ss -ti` shows the keepalive timer remaining. If it never counts down, the socket does not have SO_KEEPALIVE.
- Confirm the application actually sets the option. Many libraries leave the kernel default (2 hours).
- Match the keepalive interval to the shortest idle timeout on the path (LB, NAT, firewall). Probes that never arrive are useless.
- A sudden jump in ESTAB after a deploy is often a new connection pool that never times out.
- Do not lower `tcp_keepalive_time` globally on a host that also runs long-running batch jobs; set it per-service.

## Related Notes

- [[ss Deep Dive]]
- [[TCP IP Troubleshooting Model]]
- [[TCP Retransmission and Loss Detection]]
- [[Connection Exhaustion]]
- [[File Descriptors]]
- [[sysctl and Resource Limits]]

## Personal Lessons Learned

- A connection pool of 2000 “idle” Postgres sockets survived a 90-second network blip because keepalives were off. The next query on each connection failed, and the pool took minutes to replace them. Enabling keepalives + a 30s idle timeout made the blip a non-event.
- An LB with a 60s idle timeout and a service with the kernel default 2h keepalive produced a steady stream of “connection reset by peer” on the first request after lunch. The fix was an application-level idle closer, not a sysctl change.
