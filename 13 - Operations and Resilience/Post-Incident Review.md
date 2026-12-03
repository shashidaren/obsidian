# Post-Incident Review

## Concept

A post-incident review (or postmortem) is a blameless analysis of what happened, why, and what to change so it is less likely or less damaging next time. It turns the timeline and pain into owned actions.

## Why it matters

- Without a review, the same failure mode returns.
- Blameless focus on systems and processes produces better fixes than "be more careful".
- Documented actions with owners and dates get done; vague "we should" does not.
- Sharing the review spreads knowledge beyond the people who were paged.

## Mental Model

```
Timeline of facts → contributing factors → impact → what went well / what didn't → actions

Actions: prevent, detect faster, mitigate faster, or improve coordination.
```

Do it while memory is fresh, usually within a few days.

## Key Commands

No special commands; use the timeline captured during the incident.

```bash
# Example of collecting timeline artifacts
journalctl --since "2026-12-01 14:00" --until "2026-12-01 16:00" > timeline-logs.txt
```

Use a template (see [[Documentation and Runbooks]] or internal template).

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Review never happens | No owner, fatigue | Schedule before incident closes |
| Blame focused | Culture or framing | Start with "what made this possible" |
| No actions or no owners | Vague discussion | Force "who by when" |
| Actions not followed up | No tracking | Link to tickets, review in standup |
| Too long or too short | Scope | Stick to this incident's factors |

## Investigation Tips

- Collect the timeline first: what happened when, from logs, chat, and memory.
- Separate proximate cause from contributing factors (config, monitoring gap, process).
- Ask "how did we detect? how long to mitigate? what would have made it faster?"
- Include what went well so people don't dread the meeting.
- Publish the review internally.

## Related Notes

- [[Incident Management]]
- [[Root Cause Analysis]]
- [[Troubleshooting Methodology]]
- [[Change Management]]
- [[Documentation and Runbooks]]
- [[On-Call Practices]]

## Personal Lessons Learned

- The reviews that produced the most lasting change were the ones where we wrote the missing runbook or alert as part of the action items, not "someone should write a runbook".
- I used to skip reviews for "small" incidents. The small ones often shared root causes with later large ones.
