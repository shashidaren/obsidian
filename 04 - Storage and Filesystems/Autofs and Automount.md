# Autofs and Automount

## Concept

autofs mounts filesystems on demand and unmounts them after an idle timeout. It is the usual way to present home directories, shared project space, or backup targets without keeping every mount permanently active. The automount daemon watches a map (file, LDAP, or sss) and performs the mount when a process walks into the directory.

## Why it matters

- A hung automount looks exactly like a hung application or a high load with low CPU. Processes block in D state waiting for the mount.
- Direct maps, indirect maps, and executable maps fail in different ways; the wrong map type is a common source of “mount point does not exist” tickets.
- Timeout and ghosting behavior determine whether a down NFS server freezes the client or only the processes that touch that path.
- autofs is frequently the missing piece when “it worked after reboot but not after idle.”

## Mental Model

```
/etc/auto.master
  /home    /etc/auto.home    --timeout=300
  /-       /etc/auto.direct

indirect map (/etc/auto.home):
  user1   -rw,hard  server:/export/home/user1

direct map:
  /data/project   -rw  server:/export/project

Trigger: process does stat/open on the mount point
  → automount performs the mount
  → after timeout with no activity, umount
```

Ghosting (`browse` / `nobrowse`) controls whether the directory entries appear before the first access. For large home directories, ghosting off avoids a storm of mounts at login.

## Key Commands

```bash
# Is automount running and what maps are loaded?
systemctl status autofs --no-pager
automount -m                 # dump current maps (some distros)
cat /etc/auto.master
cat /proc/mounts | grep autofs

# Force a mount and watch
ls /home/user1
findmnt /home/user1
mount | grep user1

# Debug (restart with debug or use journal)
journalctl -u autofs -f
# or temporarily: automount -f -d -v

# Unmount idle mounts
automount -u                 # or kill -USR1 if supported

# Map lookup (when using sssd/LDAP)
getent -s sss automount home
```

Typical indirect map line:

```
*   -fstype=nfs4,rw,hard,intr,rsize=1048576,wsize=1048576  nfs.example.com:/export/home/&
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| ls hangs on /home | NFS server down or unreachable; hard mount | journalctl -u autofs, rpcinfo, server reachability |
| “No such file or directory” on first access | map syntax, key mismatch, or nobrowse + wrong path | auto.master, map file, `automount -m` |
| Mounts never expire | timeout too high or continuous access (find, backup) | timeout= in master, lsof on the mount |
| Works as root, fails for user | map permissions or executable map returning wrong path | map file mode, test the map script |
| Stale mounts after server maintenance | autofs did not notice; or direct map | umount -l, restart autofs |
| High load, many D-state processes | many users hitting a down automount | ps, /proc/PID/stack, autofs debug |
| LDAP/sssd map empty | sssd not returning automount entries | getent, sssd logs, /etc/sssd/sssd.conf |

## Investigation Tips

- Distinguish “autofs itself is broken” from “the underlying NFS/CIFS mount fails.” Check journalctl -u autofs first, then the same checks you would use for a static mount.
- Hard mounts under autofs will freeze the accessing process (and anything waiting on it) until the server returns or the mount is forcibly cleared.
- Direct maps (`/-`) and indirect maps fail differently. Confirm which type is in use before debugging the key.
- After changing maps, `systemctl reload autofs` is usually enough; a full restart is safer if mounts are already stuck.
- For home directories, prefer a reasonably short timeout and ghosting off unless users need to see the directory listing before first access.
- Executable maps must be fast and deterministic. A map script that does a slow LDAP lookup on every access will serialize logins.

## Related Notes

- [[NFS Troubleshooting]]
- [[NFSv4 idmap and Exports]]
- [[Filesystems and Mounts]]
- [[fstab and Mount Options]]
- [[High Load Low CPU]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- A “high load, low CPU” page was fifty users whose home directories were automounted from an NFS server that had been rebooted. Hard mounts + short autofs timeout would have limited the blast radius; the timeout was 0 (never expire).
- An executable map that called `getent` on every access added 200 ms to every file open under /home. Replacing it with a static map or sssd cache dropped login time dramatically.
- After an NFS server hostname change, autofs kept the old mounts until reload. Processes that already had the mount open continued; new accesses failed until `systemctl reload autofs`.
