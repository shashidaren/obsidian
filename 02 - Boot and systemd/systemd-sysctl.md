# systemd-sysctl

## Concept

`systemd-sysctl.service` applies kernel sysctl settings from `/etc/sysctl.d/*.conf`, `/usr/lib/sysctl.d/*.conf`, and `/run/sysctl.d/*.conf` at boot (and on demand). It is the modern replacement for the old `/etc/rc.d/init.d/sysctl` or distro-specific init scripts.

## Why it matters

- A sysctl that “works when I run `sysctl -w`” but disappears after reboot is almost always missing from a drop-in file, or the service was masked, or a later file overrode it.
- Order of files matters: higher lexical priority wins. A vendor file can silently override your change if you put it in the wrong directory or with a lower number.
- Some sysctls are only effective at boot (or require a reboot after the module is loaded). Applying them later does nothing useful.
- Containers and user namespaces often cannot set certain sysctls; the failure is quiet until you check the journal.

## Mental Model

```
boot
  → systemd-sysctl.service
       → reads /usr/lib/sysctl.d/*.conf   (lowest)
       → reads /etc/sysctl.d/*.conf       (overrides vendor)
       → reads /run/sysctl.d/*.conf       (highest, transient)
       → sysctl -p each file in order
  → modules loaded later can still change values
  → manual sysctl -w is ephemeral until next boot or service restart
```

Drop-in files are the source of truth. `sysctl -a` shows the current runtime values, not the configured intent.

## Key Commands

```bash
# What is currently set
sysctl -a | grep -E 'net.ipv4.ip_forward|vm.swappiness|fs.file-max'

# Apply all configured files now
systemctl restart systemd-sysctl.service
# or
sysctl --system

# See which file last set a value
sysctl -a --system 2>/dev/null | head
# better: look at the journal for the service
journalctl -u systemd-sysctl.service -n 50

# Create a proper drop-in
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/50-forward.conf
systemctl restart systemd-sysctl.service

# Confirm the service is not masked
systemctl status systemd-sysctl.service
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Value set with `sysctl -w` vanishes after reboot | Not written to a `.conf` file | `/etc/sysctl.d/`, `sysctl --system` |
| Your file is ignored | Lexical order; higher-numbered or later directory wins | `ls /etc/sysctl.d /usr/lib/sysctl.d`, journal |
| Service fails with “Invalid argument” | Sysctl not available (module not loaded, or namespaced) | journal, `lsmod`, container vs host |
| Change has no effect | Sysctl is read-only after boot or requires module parameter | docs for that key; reboot test |
| Container cannot set a sysctl | Privileged or sysctl whitelist missing | runtime config, `capsh --print` |
| `sysctl: cannot stat /proc/sys/...` | Path does not exist yet (module) | load module first or use a service dependency |

## Investigation Tips

- Always prefer a drop-in in `/etc/sysctl.d/` over editing `/etc/sysctl.conf` (many distros still read the latter via a symlink or compatibility, but drop-ins are clearer).
- After changing a file, `systemctl restart systemd-sysctl.service` is the clean way to apply everything in the correct order.
- Check the journal of the service on boot. A single bad line can cause the unit to fail and leave later settings unapplied.
- Some values (especially network and memory) are per-namespace. A setting that works on the host may be rejected or ignored inside a container.
- If a module must be loaded before the sysctl is useful, either load it early or accept that the value is applied only after the module appears.
- `sysctl -p /path/to/file` is fine for testing; the service is what runs at boot.

## Related Notes

- [[sysctl and Resource Limits]]
- [[systemd Units]]
- [[Namespaces and cgroups]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A “persistent” `ip_forward` was only in a one-off `sysctl -w` in someone’s history. After a kernel update the host stopped forwarding. The drop-in file would have survived.
- A vendor file `99-something.conf` overrode my `50-forward.conf`. I learned to check `ls` of both directories before assuming my number was high enough.
- Inside a container, `net.ipv4.ip_forward` was rejected with “Permission denied”. The host setting was irrelevant; the runtime had not allowed that sysctl.
