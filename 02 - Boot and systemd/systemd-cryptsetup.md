# systemd-cryptsetup

## Concept

`systemd-cryptsetup` is the systemd generator and helper that turns `/etc/crypttab` entries into `.device` and `.service` units. It calls `cryptsetup` at the right point in the boot (or on demand) so that encrypted volumes appear as device units that other mounts and services can `Requires=` / `After=`.

Root-on-LUKS is still primarily an initramfs concern (`rd.luks`). Non-root volumes and some root setups are handled by systemd-cryptsetup after the switch_root.

## Why it matters

- A crypttab line with the wrong UUID, a missing key file, or `nofail` in the wrong place produces a boot that either hangs or silently continues without the volume.
- Ordering bugs (service starts before the mapper device is ready) look like “application cannot find its data directory” even though crypttab is correct.
- Key-file permissions, SELinux labels, or a key file that lives on a not-yet-mounted filesystem are classic lockouts.
- `systemd-cryptsetup` status and the generated units are the fastest way to see why a volume did not open.

## Mental Model

```
/etc/crypttab
    → systemd-cryptsetup-generator
        → systemd-cryptsetup@name.service
            → cryptsetup open …
                → dev-mapper-name.device
                    → mount units that Require/After it

Root path (early):
  initramfs + rd.luks.uuid → open → switch_root
  (systemd-cryptsetup may still manage it afterwards)
```

Fields in crypttab: name, device (UUID= preferred), keyfile (or none / -), options (luks, discard, nofail, x-systemd.device-timeout=…).

## Key Commands

```bash
# What systemd thinks
systemctl status systemd-cryptsetup@data.service
systemctl status dev-mapper-data.device

# Generated unit
systemctl cat systemd-cryptsetup@data.service

# crypttab and active mappings
cat /etc/crypttab
cryptsetup status data
lsblk -f

# Manual open (same as the unit would do)
/usr/lib/systemd/systemd-cryptsetup attach data /dev/disk/by-uuid/… /path/to/key luks

# Timeout and ordering
systemctl show systemd-cryptsetup@data.service -p After -p Requires -p TimeoutStartUSec
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| Boot hangs at cryptsetup | Key file missing, wrong UUID, or waiting for console | journal, crypttab, key path |
| Boot succeeds, volume absent | `nofail` or generator skipped the entry | `systemctl status`, crypttab options |
| “Failed to start” but manual open works | Key file not available yet (ordering) or SELinux | `systemctl cat`, audit log, mount order |
| Works until key file permissions change | 0600 root required; or wrong context | `ls -lZ`, restorecon |
| Timeout too short for slow disk | Default device timeout | `x-systemd.device-timeout=` in crypttab |
| Duplicate name or stale mapper | Previous failed open left a node | `dmsetup ls`, `cryptsetup close` |
| Root unlock fails, this unit never runs | Initramfs problem, not systemd-cryptsetup | [[initramfs]], rd.luks |

## Investigation Tips

- `systemctl status systemd-cryptsetup@<name>.service` and the journal for that unit are the first two commands. The generator is usually correct; the crypttab content or the key file is not.
- Prefer `UUID=` in crypttab. Device names move; UUIDs do not.
- If the key file is on another filesystem, that filesystem must be mounted (and the unit ordered) before the cryptsetup unit runs. A key file in `/root` is fine; a key file on the volume you are trying to open is not.
- `nofail` lets the boot continue. Confirm that is intentional and that the application unit has a proper `Requires=` on the mapper device so it does not start against an empty mountpoint.
- After editing crypttab, `systemctl daemon-reload` regenerates the units. A reboot is still the real test.
- Root-on-LUKS problems almost never involve this unit. Check the initramfs and the kernel cmdline first.

## Related Notes

- [[LUKS and Disk Encryption]]
- [[initramfs]]
- [[systemd Units]]
- [[Linux Boot Process]]
- [[GRUB and Kernel Parameters]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A data volume crypttab entry used a key file in `/etc` that was mode 0644. After a hardening pass it became 0600 and the unit failed. We had no monitoring on the cryptsetup unit, only on the application. The application started, wrote to the empty mountpoint, and filled root. `Requires=` + a simple `systemctl is-active` check would have caught it.
- `nofail` on a backup volume was correct for boot resilience and incorrect for the backup job. The job ran against an empty directory and reported success. We added an explicit `ConditionPathIsMountPoint=` to the backup unit.
