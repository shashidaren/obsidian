# TCP Window Scaling

## Concept

TCP window scaling (RFC 7323) allows the receive window to grow beyond the original 16-bit 64 KiB limit by negotiating a scale factor in the SYN/SYN-ACK. Without it, high-BDP paths cannot fill a fast link no matter how large the socket buffers are.

The scale is a shift amount (0-14). Both ends must support it and agree; a middlebox that strips the option forces both sides back to 64 KiB.

## Why it matters

- A 1 Gbit path with 50 ms RTT needs roughly 6 MiB in flight. 64 KiB windows leave the link mostly idle.
- Disabled window scaling or stripped options is a common reason “we raised buffers and nothing changed.”
- Modern stacks enable it by default (`net.ipv4.tcp_window_scaling=1`). Explicit disable or old middleboxes are the usual breakage.
- Combined with TCP timestamps it also improves RTT estimation and PAWS, but timestamps can be stripped separately.

## Mental Model

```
SYN: WinScale option (shift = N)
SYN-ACK: WinScale option (shift = M)
effective max window = 65535 << min(N, M)

If either side omits the option or a middlebox removes it:
  both fall back to 64 KiB maximum
```

Socket buffer limits (`tcp_rmem`/`tcp_wmem`) still cap what the local stack will advertise or send. Window scaling only removes the 64 KiB protocol ceiling.

## Key Commands

```bash
# Is window scaling enabled?
sysctl net.ipv4.tcp_window_scaling

# Confirm a live connection negotiated it
ss -i sport = :443 | head
# look for wscale:X,rscale:Y

# Capture the handshake
tcpdump -i any -nn 'tcp[tcpflags] & (tcp-syn) != 0' -c 20

# Force off for a test (do not leave this on)
sysctl -w net.ipv4.tcp_window_scaling=0
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Throughput capped ~50-100 Mbit/s on a long path despite large buffers | window scaling not negotiated | `ss -i` wscale, tcpdump SYN options |
| `ss -i` shows wscale:0 or missing | middlebox stripped option or disabled | capture both ends, middlebox config |
| Raised `tcp_rmem` had no effect | peer window or cwnd is the limit | `ss -i` on both sides |
| Intermittent after path change | new middlebox or firewall | compare captures before/after |
| Old application hard-codes small windows | SO_RCVBUF without scaling awareness | app strace or setsockopt |

## Investigation Tips

- Always check `ss -i` for `wscale`/`rscale` on a slow long-path connection before you touch buffers.
- Capture the SYN and SYN-ACK. If the WinScale option is present on one side and missing on the other, something in the middle removed it.
- Window scaling is negotiated once per connection. A later sysctl change does not affect existing sockets.
- Combined with [[TCP Memory and Socket Buffers]] — scaling removes the protocol limit; buffers set the local limit.
- Do not disable window scaling “to fix” something unless you have a specific middlebox bug. The default is correct for almost every modern path.

## Related Notes

- [[TCP Memory and Socket Buffers]]
- [[TCP Congestion Control]]
- [[TCP Retransmission and Loss Detection]]
- [[Path MTU Discovery and Blackholes]]
- [[ss Deep Dive]]
- [[sysctl and Resource Limits]]

## Personal Lessons Learned

- A cross-Atlantic backup job was stuck at ~80 Mbit/s. Buffers were already 16 MiB. `ss -i` showed wscale:0. A transparent proxy in the path was stripping TCP options. Bypassing it restored line-rate.
- I once “fixed” a slow link by raising buffers on a host that had `tcp_window_scaling=0` from an old tuning guide. The change did nothing until the sysctl was set back to 1 and new connections were opened.
