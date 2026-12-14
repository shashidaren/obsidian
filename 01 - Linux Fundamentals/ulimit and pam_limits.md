# ulimit and pam_limits

## Concept

`ulimit` is a shell builtin that reads and sets the resource limits of the current shell and anything it starts. The limits a process actually has come from the kernel (`RLIMIT_*`), which are set by PAM (`pam_limits`), by systemd (`LimitNOFILE=` etc.), or by the process itself.

`/etc/security/limits.conf` is only consulted for login paths that run `pam_limits`. A systemd service ignores it unless you also set the limits in the unit.

## Why it matters

- “Too many open files” after a unit restart is almost always a systemd unit that did not pick up `limits.conf`.
- A user who can open 1M files from an interactive shell and 1024 from a service is not a mystery once you compare `/proc/PID/limits`.
- `ulimit -n` in your SSH session does not describe the service you just restarted.

## Mental Model

```
login / ssh / sudo (PAM)
    → pam_limits.so
    → /etc/security/limits.conf + limits.d/
    → setrlimit on the session

systemd service
    → LimitNOFILE=, LimitNPROC=, ...
    → setrlimit on the service
    → ignores limits.conf unless you use pam or a wrapper

ulimit -n
    → reports the soft limit of *this* shell
```

Hard limit is the ceiling. Soft limit is what the process is currently held to. A process can raise its soft limit up to the hard limit.

## Key Commands

```bash
# This shell
ulimit -a
ulimit -n          # open files soft
ulimit -Hn         # open files hard

# A running process (the truth)
cat /proc/<PID>/limits
# or
prlimit -p <PID>

# systemd unit
systemctl show <unit> -p LimitNOFILE -p LimitNPROC
systemctl cat <unit> | grep -i limit

# What PAM would apply
grep -v '^#' /etc/security/limits.conf /etc/security/limits.d/*.conf
```

Set for a unit:

```
[Service]
LimitNOFILE=65536
LimitNPROC=4096
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Service hits 1024 open files, shell does not | Unit has no LimitNOFILE | `/proc/PID/limits`, unit file |
| `ulimit -n` shows 1024 after you edited limits.conf | No new login, or PAM not in the path | new ssh, `pam` stack |
| Limits.conf change ignored by cron | cron does not always run pam_limits | cron unit or `/etc/security/limits.d` |
| Container has low NOFILE | Runtime default, not the host limits.conf | container runtime config, `/proc/1/limits` |
| `prlimit` fails | Permission or very old util-linux | `cat /proc/PID/limits` |
| Hard limit lower than soft | Someone lowered the hard limit | `/proc/PID/limits` |

## Investigation Tips

- Always read `/proc/PID/limits` of the process that failed. The shell you are typing in is a different process with different limits.
- systemd `LimitNOFILE=infinity` is a large number, not truly infinite. Check the actual value in `/proc`.
- A drop-in in `/etc/systemd/system/foo.service.d/limits.conf` overrides the vendor unit. `systemctl cat` shows the effective unit.
- PAM limits apply to login. Services, timers, and container entrypoints usually do not go through that path.
- After you raise NOFILE, the process must be restarted to pick it up. Existing processes keep the old limit.

## Related Notes

- [[sysctl and Resource Limits]]
- [[File Descriptors]]
- [[systemd Units]]
- [[Users Groups and Permissions]]
- [[procfs for Troubleshooting]]

## Personal Lessons Learned

- A Java service died with “Too many open files” every Monday. limits.conf had `nofile 65536` for the user. The unit had no `LimitNOFILE`. Interactive `su - user` worked; the service did not. The unit drop-in fixed it. The limits.conf change had been cargo-culted for years.
- A container runtime defaulted to 1024 NOFILE. The host limits.conf was irrelevant. The fix was in the runtime config and the pod spec, not on the node.
