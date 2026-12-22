# Configuration Drift Detection

## Concept

Drift is the gap between the configuration you believe is deployed and the configuration that is actually running. Detection is the periodic or on-demand comparison that surfaces that gap before it becomes an incident.

## Why it matters

- Manual hotfixes, failed Ansible runs, and “temporary” changes accumulate. The next person who applies the intended config overwrites the hotfix, or the hotfix is the only thing keeping the service up.
- Drift is how “it works on this host” becomes “it fails on the other three.”
- Without detection, the source of truth (git, Ansible, image) is a polite fiction.

## Mental Model

```
desired state (git / Ansible / image)
    ↔ actual state (running config, packages, sysctl, units)
    → diff
    → alert or auto-remediate (with care)
```

Prefer detecting drift over silently correcting it until you understand why the drift appeared.

## Key Commands

```bash
# Ansible
ansible-playbook site.yml --check --diff
ansible all -m setup --tree /tmp/facts

# Direct comparison
diff -u <(ssh host1 cat /etc/sysctl.d/99-custom.conf) <(ssh host2 cat /etc/sysctl.d/99-custom.conf)

# systemd and packages
systemctl is-enabled --quiet nginx || echo drifted
rpm -qa --last | head

# File integrity (complementary)
aide --check
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| `--check` shows massive diff after “no changes” | someone edited live, or playbook is wrong | git log, last Ansible run, manual changes |
| One host in a group behaves differently | drift on that host | compare sysctl, units, packages, mounts |
| Auto-remediation loops | detection and correction fight each other | logs of both jobs |
| Drift report ignored | too noisy, no owner | reduce scope, alert only on critical files |
| Image rebuild “fixes” it then it returns | something re-applies the bad config | cloud-init, cron, config management agent |

## Investigation Tips

- Start with the critical files (sshd_config, sysctl, firewall, unit overrides) rather than a full filesystem diff.
- `--check --diff` is the cheapest drift detector you already have. Run it on a schedule and page on unexpected changes.
- When drift is found, decide whether the live state or the desired state is correct before you “fix” it.
- Pair with [[AIDE and Integrity Checking]] for files that should never change between deploys.

## Related Notes

- [[Ansible for Linux Admins]]
- [[IaC Drift]]
- [[AIDE and Integrity Checking]]
- [[Change Management]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A host that “needed” a one-line sysctl change during an incident never had the change put back into Ansible. Six months later the same symptom returned on a newly built host. The drift check would have caught it the next day.
- Auto-remediation of sshd_config overwrote a temporary AllowUsers exception that was the only reason the on-call engineer could still log in. Detect first, remediate after a human looks.
