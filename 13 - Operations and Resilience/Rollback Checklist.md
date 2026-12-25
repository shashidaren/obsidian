# Rollback Checklist

## Concept

A rollback is a planned reversal of a change, not an improvised recovery. The checklist exists so that the person who is tired at 02:00 does not have to invent the steps while the service is down.

It covers the change itself, the data, the configuration, and the verification that the old state is actually back.

## Why it matters

- Most prolonged outages are not the original bug; they are the failed rollback that followed it.
- A change that cannot be rolled back is a higher-risk change. Knowing that before you start changes the approval and the window.
- Configuration management, package versions, and database migrations each need their own rollback path. One checklist does not fit all.
- Verification after rollback is as important as the rollback itself. “We put the old package back” is not the same as “the service is serving correct data”.

## Mental Model

```
before change
    → snapshot / backup / package version pinned
    → known-good config committed
    → health checks green

during
    → change applied
    → verify or abort

rollback
    → reverse the change in the opposite order
    → restore data if the change mutated it
    → re-verify the original health checks
```

Order matters. Rolling back the application before the schema migration leaves the app talking to a schema it does not understand.

## Key Commands

```bash
# Package rollback (dnf/yum example)
dnf history list
dnf history undo <id>

# Config
git -C /etc status
git -C /etc checkout -- path/to/file

# systemd
systemctl restart <unit>
systemctl is-active <unit>

# Quick health
curl -fsS http://127.0.0.1/health || echo FAIL
ss -lnt | grep :443
```

Document the exact commands in the change ticket before you start.

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Rollback leaves service down | Wrong order (app before schema) | change plan, migration direction |
| Config “rolled back” but unit still uses new file | Drop-in or override not reverted | `systemctl cat`, `find /etc/systemd` |
| Package undo fails | Transaction dependency | `dnf history info`, manual downgrade |
| Data still in new format | Migration not reversed | DB migration tool status |
| Health check passes but clients fail | Cache, DNS, or load-balancer still pointing at new | client path, TTL |
| Partial rollback | Only some hosts reverted | inventory, configuration management run |

## Investigation Tips

- Write the rollback steps in the change request while you are calm. Do not discover them during the incident.
- Test the rollback on a non-production host if the change is non-trivial. A rollback that has never been executed is a hypothesis.
- After rollback, run the same verification you used to call the change successful. Do not invent new checks under pressure.
- Keep the previous package version available in the local repo or cache. `dnf history undo` fails if the old RPM is gone.
- For configuration-managed hosts, the rollback is often “revert the commit and run the tool”, not a manual edit. Manual edits get overwritten on the next run.

## Related Notes

- [[Change Management]]
- [[Incident Management]]
- [[Maintenance Windows and Drain]]
- [[Documentation and Runbooks]]
- [[Post-Incident Review]]
- [[dnf History and Rollback]]
- [[apt History and Pinning]]

## Personal Lessons Learned

- We rolled back an application package but left the database migration in place. The old binary refused to start. The fix was a forward migration to a compatible schema, not a further rollback. The change plan had listed the migration as “irreversible” and we had ignored that line.
- A systemd drop-in was added for a limit change. The rollback removed the main unit file edit but left the drop-in. The service came back with the new (and still wrong) limit. `systemctl cat` would have shown it immediately.
