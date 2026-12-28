# SELinux Troubleshooting

## Concept

SELinux is a mandatory access control system. Every process runs in a domain; every file, socket, and port has a type. An action is allowed only if a policy rule exists for that domain + type + class.

Denials are logged to the audit log (and often also journal). They are the primary signal when something "works as root in permissive but fails in enforcing".

## Why it matters

- A service that starts fine under `setenforce 0` and fails under enforcing is almost always an SELinux denial, not a bug in the application.
- Custom policies or restored contexts after a backup are common sources of sudden denials after a change window.
- Ignoring AVC messages and just setting permissive is how you accumulate technical debt that bites during the next audit or incident.

## Mental Model

```
process (domain: httpd_t)
    tries to open file (type: user_home_t)
        policy has no allow rule
            AVC denial logged
            action blocked (enforcing) or allowed (permissive)

setenforce 0          # temporary permissive (lost on reboot)
setenforce 1          # back to enforcing
restorecon -Rv /path  # fix file contexts to match policy
```

`ausearch` and `audit2allow` are the main investigation tools. `audit2allow` is a suggestion, not a license to load whatever it prints.

## Key Commands

```bash
getenforce
sestatus

# Recent denials
ausearch -m avc -ts recent
ausearch -m avc -ts today | audit2allow -w

# Why a specific path is denied
ls -Z /path/to/file
ps -eZ | grep httpd

# Temporary permissive for one domain (if policy allows)
semanage permissive -a httpd_t

# Fix contexts after a restore or move
restorecon -Rv /var/www
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Service fails only in enforcing | Missing allow rule or wrong context | `ausearch -m avc`, `ls -Z` |
| Works after `setenforce 0` | AVC denial | audit log |
| Denials after restore from backup | Contexts not restored | `restorecon`, `ls -Z` |
| Custom port denied | Port not in the right type | `semanage port -l` |
| `audit2allow` suggests a huge module | Over-broad or wrong diagnosis | read the actual AVC first |
| No AVC but still blocked | dontaudit rule or different MAC | `semodule -DB`, other MAC systems |

## Investigation Tips

- Always capture the AVC before you change anything. `ausearch -m avc -ts recent` is the starting point.
- Prefer `restorecon` over a custom module when the file is simply in the wrong context.
- `audit2allow -M mymodule` produces a module; review it. Loading an allow-all module is rarely the right fix.
- Permissive mode is for diagnosis, not for production. Put it back to enforcing and verify.
- After a policy change, confirm with a fresh AVC search that the specific denial is gone.

## Related Notes

- [[SELinux Basics for Admins]]
- [[Auditd Deep Dive]]
- [[systemd Service Hardening]]
- [[Troubleshooting Methodology]]
- [[Users Groups and Permissions]]

## Personal Lessons Learned

- A web server that "randomly" could not read uploaded files after a backup restore was missing `httpd_sys_rw_content_t`. `restorecon` fixed it; the application team had already spent a day on permissions and ownership.
- I once loaded an `audit2allow` module that allowed `httpd_t` to read user home directories. It solved the immediate ticket and created a larger problem. Now I read the AVC and the suggested rule before loading anything.
