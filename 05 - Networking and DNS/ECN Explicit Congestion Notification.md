# ECN Explicit Congestion Notification

## Concept

ECN lets routers mark packets (instead of dropping them) when they experience congestion. Endpoints that negotiate ECN see the mark and reduce their send rate the same way they would after a loss, but without the retransmission.

It is negotiated in the TCP handshake (ECE/CWR flags) and carried in the IP header (ECT/CE bits). Both ends and the path must support it.

## Why it matters

- On loss-based congestion control, ECN can reduce latency under load because the sender slows down before the queue overflows.
- Middleboxes that clear or mishandle the ECN bits cause silent fallback to non-ECN or, worse, blackholes.
- Some older firewalls and load balancers drop or reset ECN-negotiated flows. The symptom is “works with ECN off, fails with ECN on”.
- You cannot assume the path supports ECN just because both hosts have it enabled.

## Mental Model

```
SYN with ECE+CWR
    → if peer also supports ECN, connection is ECN-capable
        → router sets CE bit on congestion
            → receiver echoes ECE
                → sender reduces cwnd and sets CWR

If any hop clears the bits or drops ECE/CWR, negotiation fails and the connection falls back.
```

Linux sysctls:

- `net.ipv4.tcp_ecn` — 0 off, 1 on for both, 2 server-only (default on many distros)

## Key Commands

```bash
# Current setting
sysctl net.ipv4.tcp_ecn

# Per-connection (ss)
ss -ti dst example.com
# look for ecn, ece, cwr in the info line

# Packet capture
tcpdump -ni eth0 'tcp[tcpflags] & (tcp-ece|tcp-cwr) != 0'
# or IP ECN bits
tcpdump -ni eth0 'ip[1] & 0x03 != 0'

# Temporary test
sysctl -w net.ipv4.tcp_ecn=0   # disable to test path
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Connections hang or reset only when ECN is on | Middlebox drops ECE/CWR or CE | `tcp_ecn=0` test, tcpdump on both ends |
| ECN negotiated but no CE marks ever seen | Path has no ECN-capable routers, or marks are cleared | capture, `ss -ti` |
| One direction works, the other does not | Asymmetric middlebox | capture both ways |
| Latency unchanged after enabling ECN | Loss-based CC already reacting to drops, or no congestion | compare with and without under load |
| Blackhole after enabling on a fleet | Corporate firewall or cloud LB | rollback `tcp_ecn`, open a path ticket |

## Investigation Tips

- The fastest test is `sysctl -w net.ipv4.tcp_ecn=0` on the client (or server) and retry. If the flow starts working, the path or the peer mishandles ECN.
- Capture the handshake. ECE and CWR must appear in the SYN and SYN-ACK for negotiation to succeed. If they disappear mid-path, a middlebox is stripping them.
- `ss -ti` shows whether the live connection negotiated ECN. “ecn” in the info line means yes.
- Do not enable ECN globally on a production fleet without a canary. Some legacy equipment still blackholes it.
- ECN is orthogonal to the congestion-control algorithm. BBR, CUBIC, and others can all use ECN signals when they are present.

## Related Notes

- [[TCP Congestion Control]]
- [[TCP Retransmission and Loss Detection]]
- [[Path MTU Discovery and Blackholes]]
- [[tcpdump Deep Dive]]
- [[ss Deep Dive]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A new cloud load balancer dropped SYN packets that had ECE set. Clients with `tcp_ecn=1` could not connect; clients with it off could. The fix was a balancer firmware update; the workaround was `tcp_ecn=2` (server-only) until the upgrade.
- Enabling ECN on a low-latency trading path reduced tail latency under burst because the sender slowed on CE marks instead of waiting for loss. The improvement only appeared once the switches actually marked; before that the sysctl was a no-op.
