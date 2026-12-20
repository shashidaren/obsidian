# fwupd and Firmware Updates

## Concept

`fwupd` is the userspace tool that talks to the Linux Vendor Firmware Service (LVFS) and to vendor-specific update mechanisms (UEFI capsules, Redfish, device-specific protocols). It updates the firmware that lives below the OS: UEFI, NICs, storage controllers, BMC, Thunderbolt, CPU microcode in some paths.

It is not a package manager. A successful `fwupdmgr update` still needs a reboot (or a power cycle for some devices) before the new firmware is running.

## Why it matters

- Unpatched BMC, NIC, or storage controller firmware is a silent attack surface that OS patching does not cover.
- A bad firmware update can brick a host or make it unbootable. The blast radius is larger than a kernel package.
- Cloud and virtual machines often have no fwupd path; bare metal and appliances do.
- Auditors and security scanners increasingly ask for firmware versions, not just `rpm -q`.

If you do not know how a host gets its UEFI and controller firmware, you do not have a complete patching strategy.

## Mental Model

```
LVFS metadata  →  fwupd daemon  →  device-specific plugin
    →  stage capsule / flash
        →  reboot or power cycle
            →  new version visible in /sys or via fwupdmgr get-devices
```

Two clocks again:

- Package version of `fwupd` itself (the tool).
- Firmware version reported by the device after the next boot.

`fwupdmgr` can also install local `.cab` files when the device is not on LVFS or when air-gapped. Those still go through the same staging and reboot path.

## Key Commands

```bash
# Is the daemon running and can it see devices?
systemctl status fwupd
fwupdmgr get-devices
fwupdmgr get-updates

# What is currently installed (post-boot view)
fwupdmgr get-devices --json | jq '.[].Version'

# Refresh metadata (needs network or a local metadata file)
fwupdmgr refresh

# Apply (will schedule reboot for most devices)
fwupdmgr update
# or non-interactive
fwupdmgr update --no-reboot-check   # still needs the reboot later

# Local file (air-gap or vendor drop)
fwupdmgr install /path/to/firmware.cab

# History and what changed
fwupdmgr get-history
journalctl -u fwupd -b
```

Useful filters:

```bash
fwupdmgr get-devices | grep -E 'Device|Version|Update'
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| No devices listed | Daemon not running, or hardware not supported | `systemctl status fwupd`, `get-devices` |
| Updates available but `update` does nothing | Needs reboot, or plugin failed to stage | journal, `get-history` |
| Host does not come back after firmware update | Bad capsule, wrong device, or BMC locked | OOB console, previous firmware if dual-bank |
| Scanner still shows old version | Reboot never happened, or wrong device reported | `get-devices` after reboot |
| Air-gapped host has no metadata | `refresh` never ran with a local file | supply metadata + cab offline |
| Only some devices update | Plugin missing or device locked by vendor tool | `get-devices` plugins, vendor docs |
| Update succeeds, device still old | Power cycle required, not just reboot | device-specific; check history |

## Investigation Tips

- Treat firmware updates like kernel updates: snapshot or have OOB, one host at a time, verify after reboot.
- `fwupdmgr get-devices` before and after is the evidence, not the exit code of the update command.
- Some devices (especially storage and BMC) require a full power cycle. A reboot is not enough. Document that in the change.
- On systems with Secure Boot, the capsule must be signed in a way the firmware accepts. A rejected update usually appears in the journal before the reboot.
- LVFS is not the only source. Vendor tools (iLO, iDRAC, MegaRAID, etc.) still exist and may conflict with fwupd. Know which path you are using.
- After a successful update, re-check the same host’s BMC and NIC firmware from the OOB side if you have it. OS view and BMC view can disagree.

## Related Notes

- [[Patching Strategy]]
- [[Major Version Upgrades]]
- [[Kernel Live Patching]]
- [[GRUB and Kernel Parameters]]
- [[Out of Band and IPMI]]
- [[Secure Boot and mokutil]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A NIC firmware update that “succeeded” left the host with the old version because we only rebooted. The device needed a power cycle. The change ticket now says “confirm with get-devices after power cycle”.
- I once ran `fwupdmgr update` on a host that also had a vendor BMC tool running. They fought over the same device. One updater at a time.
- Air-gapped sites need the metadata and the cab files staged in advance. Discovering that during an emergency CVE window is too late.
