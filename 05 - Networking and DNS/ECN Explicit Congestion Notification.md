# ECN Explicit Congestion Notification

## Concept

ECN lets routers mark packets (instead of dropping them) when a queue is building. The TCP receiver echoes the mark in the ACK; the sender treats it as a congestion signal and reduces its window. No packet is lost, so the cost of the signal is lower than a drop.

Linux enables ECN for outgoing connections by default on many distributions (`net.ipv4.tcp_ecn = 2` or `1`). Middleboxes that do not understand ECN can still drop or rewrite the bits.

## Why it matters

- On shallow-buffered paths (cloud, Wi-Fi, small switches) ECN can keep throughput high while loss-based CUBIC collapses.
- Broken middleboxes that clear or drop CE-marked packets produce mysterious “some sites are slow” or connection resets that only appear when ECN is on.
- `ss -ti` shows `ecn` flags and `retrans` separately. A flow with ECN marks but no retransmits is reacting to marks, not to loss.
- Disabling ECN system-wide is a blunt workaround. Prefer fixing the middlebox or scoping the sysctl.

## Mental Model

```
queue building at router
    → mark IP ECT/CE instead of drop (if ECN negotiated)
    → receiver sets ECE in TCP header
    → sender reduces cwnd (same as a loss signal for most algorithms)

Negotiation: SYN with ECE+CWR; peer must reply with ECE.
If either side or a middlebox does not support it, fall back to loss-based.
```

`tcp_ecn` values:

| Value | Meaning |
|-------|---------|
| 0 | Disabled |
| 1 | Enabled for incoming and outgoing |
| 2 | Enabled for outgoing only (common default) |

## Key Commands

```bash
sysctl net.ipv4.tcp_ecn
# 2 is typical

# Live flow
ss -ti dst example.com
# look for ecn, ece, cwr, retrans, cwnd

# Counters
nstat -az | grep -i ecn
# or
cat /proc/net/netstat | tr ' ' '\n' | grep -i ecn

# Temporarily disable for testing
sysctl -w net.ipv4.tcp_ecn=0
# persist in /etc/sysctl.d/
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Some destinations slow only with ECN on | Middlebox drops CE or ECE | compare with `tcp_ecn=0`, tcpdump ECE/CE |
| Connection resets on certain paths | Firewall or load balancer mishandles ECN | `tcpdump` flags, vendor notes |
| Throughput fine, but `ss` shows frequent ECE | Path is marking; algorithm is reacting | expected; check if marks are excessive |
| ECN “does nothing” | Peer or path does not negotiate | SYN/ACK flags in capture |
| Only IPv6 or only certain apps affected | sysctl is IPv4; app sets its own | `tcp_ecn`, `ss -ti` per socket |
| Cloud LB blackholes CE packets | Provider bug or feature flag | test with ECN off, open ticket |

## Investigation Tips

- Capture both ends if possible. A CE mark on the forward path and an ECE on the return path is the normal signal. A CE that disappears is a middlebox.
- `tcpdump -nn -i any 'tcp[tcpflags] & (tcp-ece|tcp-cwr) != 0'` is a quick filter for ECN signalling.
- When a site is slow, try `tcp_ecn=0` on the client as a diagnostic, not as the permanent fix. If the problem vanishes, the path is the suspect.
- BBR and CUBIC both react to ECN, but the degree differs by version. Check the kernel and the algorithm in `ss -ti`.
- Do not assume ECN is end-to-end. Many enterprise firewalls still clear the bits or drop the packet.
- After a kernel or sysctl change, existing connections keep the ECN state they negotiated. Test with a new connection.

## Related Notes

- [[TCP Congestion Control]]
- [[TCP IP Troubleshooting Model]]
- [[ss Deep Dive]]
- [[tcpdump Deep Dive]]
- [[Path MTU Discovery and Blackholes]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A batch of cloud VMs suddenly had 20 % lower throughput to one SaaS API. `tcp_ecn=0` restored it. The provider’s load balancer was dropping CE-marked packets. We left ECN off only for that destination via a small setsockopt wrapper until the provider fixed it.
- I once disabled ECN fleet-wide because one broken firewall made SSH slow. The better fix was a per-prefix exception; the rest of the internet benefited from the marks.
