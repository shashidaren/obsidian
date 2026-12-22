# Incident Communication

## Concept

Incident communication is the deliberate, timed sharing of status, impact, and next steps with the people who need it. It is not the same as the technical troubleshooting, and it is not optional once more than one person is involved.

## Why it matters

- Stakeholders make decisions (customer comms, failover, rollback) based on what they hear. Silence is interpreted as “nothing is happening” or “it is worse than you are saying.”
- Duplicate work and conflicting changes happen when responders are not aligned.
- Post-incident reviews are harder when the timeline of “what we told people” is missing.

## Mental Model

```
detect
    → acknowledge (internal)
    → assess impact
    → communicate status + ETA or “unknown”
    → update on a cadence
    → resolve and close the loop
```

Cadence beats perfection. “We are still investigating, next update in 15 minutes” is better than silence while you chase a perfect root cause.

## Key Commands / Practices

```bash
# Useful facts to have ready
date -u
hostname -f
systemctl status service --no-pager -l | head -20
journalctl -u service --since '30 min ago' --no-pager | tail -30
```

Template for an update:

```
Status: investigating / mitigating / resolved
Impact: <who/what is affected>
Started: <UTC>
Next update: <time or “when we know more”>
Current action: <one sentence>
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Stakeholders surprised by impact | no early “we are looking” message | timeline of first alert vs first comms |
| Conflicting messages | multiple people posting independently | single incident channel / lead |
| Updates stop | responder deep in troubleshooting | timer or second person owns comms |
| “Resolved” then immediate reopen | verification skipped | confirm from the user/service perspective |
| Blame in the live channel | stress | move technical debate to a side thread |

## Investigation Tips

- Separate the incident channel (status) from the technical war-room channel.
- Write the impact in user terms (“login fails for EU users”) not only component terms (“auth pod CrashLoop”).
- If you do not know the ETA, say so and give the next update time.
- After resolution, one short “resolved, monitoring” message closes the loop; the detailed timeline belongs in the post-incident review.

## Related Notes

- [[Incident Management]]
- [[Post-Incident Review]]
- [[On-Call Practices]]
- [[Troubleshooting Methodology]]
- [[Change Management]]

## Personal Lessons Learned

- The longest incident I ran had excellent technical progress and almost no external updates. The business team had already started a customer email by the time we posted “still working on it.” A 15-minute cadence would have changed the tone.
- Two engineers independently restarted the same service because neither saw the other’s message. One shared channel and one incident lead fixed that pattern.
