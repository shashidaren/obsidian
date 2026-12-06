# NFSv4 idmap and Exports

## Concept

NFSv4 replaces the UID/GID-on-the-wire model of NFSv3 with string-based identity (user@domain) and a stateful protocol. `idmapd` (or the kernel idmapper) translates those strings to local UIDs/GIDs. Export options, the idmap domain, and whether Kerberos is required determine whether files appear owned by the right user or by `nobody`.

## Why it matters

- “Everything is owned by nobody” after an NFSv4 migration is almost always an idmap domain mismatch, not a permissions bug.
- root_squash / all_squash still apply; they interact with idmapping in non-obvious ways.
- NFSv4.1/4.2 sessions and delegations change failure modes: a server reboot can leave clients with stale state until the grace period ends.
- Export changes require `exportfs -r` (or nfs-server reload); clients may still need a remount for some option changes.

## Mental Model

```
Client                          Server
------                          ------
open/stat                     nfsd
  → string owner “user@domain”   → idmapd / kernel map
  → local UID                   → local UID on server

/etc/idmapd.conf
  Domain = example.com          # must match on client and server

/etc/exports
  /export  10.0.0.0/8(rw,sync,no_subtree_check,root_squash)
```

NFSv4 pseudo-filesystem: the server presents a single namespace. Exports are attached under it. Clients mount `server:/` or `server:/export` depending on configuration.

## Key Commands

```bash
# Client: what version and options are actually in use?
findmnt -t nfs4
nfsstat -m
cat /proc/mounts | grep nfs4

# idmap domain
grep -E '^Domain' /etc/idmapd.conf
# debug (if nfs-idmapd or nfsidmap is available)
nfsidmap -d

# Server exports
exportfs -v
exportfs -r                     # re-export after editing /etc/exports
cat /var/lib/nfs/etab

# RPC and nfsd
rpcinfo -p localhost
systemctl status nfs-server nfs-idmapd

# Force a clean remount on the client after idmap or export changes
umount /mnt/data
mount -t nfs4 -o nfsvers=4.2 server:/export /mnt/data
```

Minimal matching idmap config on both sides:

```
[General]
Domain = example.com

[Mapping]
Nobody-User = nobody
Nobody-Group = nobody
```

## Common Failure Modes & Symptoms

| Symptom | Likely cause | First checks |
|---------|--------------|--------------|
| All files owned by nobody | idmap Domain mismatch | Domain= on client and server, remount |
| Permission denied for correct user | root_squash, wrong export client spec, or idmap failure | exportfs -v, id on both sides, ls -ln |
| Stale file handle after server change | export path moved or filesystem recreated | remount; avoid changing the exported path |
| Mount hangs or times out | firewall, nfsd down, DNS | rpcinfo, ss -tlnp \| grep 2049, DNS |
| Works with nfsvers=3, fails with 4 | idmap or pseudo-fs configuration | compare mount options, idmapd status |
| Delegations cause lockups | client holds delegation across server event | nfsstat, server grace period, remount |
| “Access denied by server” | export does not include client IP/net | exportfs -v, showmount -e |

## Investigation Tips

- Confirm the mount is actually NFSv4 (`findmnt -t nfs4` or `nfsstat -m`). Many “idmap” tickets are still v3.
- Domain must be identical (including case and trailing dots) on every client and the server. A hostname change that altered the default domain is a classic trigger.
- After fixing idmapd.conf, restart nfs-idmapd (or the nfs client services) and remount. Existing mounts keep the old mapping.
- `ls -ln` shows the numeric UID the client is using. Compare with `id` and with the server’s passwd/group.
- root_squash maps root to nobody/anonymous regardless of idmap. That is usually desired; do not disable it to “fix” ownership.
- For Kerberos (sec=krb5), idmap still applies for the string-to-UID step after the GSS context is established. Both must be correct.

## Related Notes

- [[NFS Troubleshooting]]
- [[Autofs and Automount]]
- [[Kerberos Operations]]
- [[Users Groups and Permissions]]
- [[Filesystems and Mounts]]
- [[Troubleshooting Methodology]]

## Personal Lessons Learned

- An entire home-directory migration to NFSv4 showed every file as nobody. The server Domain was the old NIS domain; clients had the new DNS domain. One line in idmapd.conf and a remount fixed it. The export permissions were never wrong.
- A “permission denied” for application users while root could read was root_squash plus an idmap that mapped the app user to an unexpected local account on the server. `ls -ln` on both sides ended the debate.
- After a server hostname change, clients kept working until the next remount, then everything became nobody. The default Domain is derived from the hostname on some configurations; set it explicitly.
