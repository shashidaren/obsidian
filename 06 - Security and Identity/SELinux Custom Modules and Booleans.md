# SELinux Custom Modules and Booleans

## Concept

Booleans are runtime on/off switches for common policy decisions (`httpd_can_network_connect`, `ftpd_full_access`, …). Custom modules are small policy packages you build when a boolean does not exist and you do not want to run permissive forever.

Both are preferable to `setenforce 0` or a blanket `allow` in the base policy.

## Why it matters

- Permissive mode hides the next denial until someone turns enforcing back on at the worst moment.
- A custom module that is too broad (`allow domain self:process *`) is effectively a permanent hole.
- Booleans are the supported way to enable the 80 % case without writing policy. Ignoring them and writing a module is extra work and extra risk.
- Modules and booleans survive reboots only if they are installed/persistent. A one-shot `setsebool` without `-P` disappears.

## Mental Model

```
denial in audit.log
    → ausearch / sealert suggests a boolean?
         yes → setsebool -P and done
         no  → audit2allow -M mymodule → checkmodule/semodule_package → semodule -i
    → test in enforcing
    → if still denied, refine (don’t just add another allow)
```

Never install a module you have not read. `audit2allow` will happily generate `allow … *` if you feed it a noisy log.

## Key Commands

```bash
# Booleans
getsebool -a | grep httpd
setsebool -P httpd_can_network_connect on
semanage boolean -l | grep httpd

# Generate a module from recent denials (review the .te!)
ausearch -m avc -ts recent | audit2allow -M localfix
cat localfix.te
semodule -i localfix.pp

# List / remove
semodule -l | grep localfix
semodule -r localfix

# Context and current mode
sestatus
ls -Z /path
restorecon -Rv /path
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Works until reboot | `setsebool` without `-P` or module not installed | `semanage boolean -l`, `semodule -l` |
| Still denied after module | Module too narrow or wrong type | new AVC, `sesearch` |
| Module allows far too much | Blind `audit2allow` on a long log | read the `.te` before `-i` |
| File has wrong context after move | Missing fcontext / restorecon | `ls -Z`, `matchpathcon` |
| Boolean exists but nobody set it | Policy already had the switch | `getsebool`, sealert suggestion |

## Investigation Tips

- `sealert -a /var/log/audit/audit.log` (or the journal equivalent) is still the fastest way to see whether a boolean already covers the denial.
- Always cat the `.te` that `audit2allow` produced. If it contains `allow … { * }` or very broad permissions, narrow the source log or write the allow by hand.
- After installing a module, reproduce the action in enforcing mode. Permissive testing only proves the module loads.
- `semodule -l` shows priority. A local module at priority 400 overrides the distro module. Know which one is active.
- File context problems are fixed with `semanage fcontext` + `restorecon`, not with a process allow rule.

## Related Notes

- [[SELinux Deep Dive]]
- [[SELinux Basics for Admins]]
- [[SELinux Troubleshooting]]
- [[Auditd Deep Dive]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A web app needed to connect to a database on another host. The boolean `httpd_can_network_connect_db` already existed. Someone had written a custom module instead. The module was broader than the boolean and stayed after the app was decommissioned.
- I installed an `audit2allow` module generated from a week of logs. It contained an allow for `execmem` that I did not notice. Removing the module and fixing the actual library path was the real remediation.
