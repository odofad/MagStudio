# Server layout

Status: proposed 18 December 2026. Every program in the family follows this on a server, so that nothing ends up scattered and the backup manager (PLAN §4) can work without knowing any program's insides.

## 1. The rules

1. **One parent dataset per program**, on the server's main pool, mounted at **`/srv/<app>`**. Everything the program keeps on the server lives under it.
2. **The same standard datasets in every program** (§2), with the same names, settings and snapshots. A program adds its own data datasets beside them (§3).
3. **A program never writes into another program's tree.** It reads another program only through that program's `event_folder` and read groups (`docs/event-folder.md`).
4. **Each program installs itself** (owner, 18 December 2026). Its installer creates only its own datasets, accounts, groups and files, following this document, and adopts them if they already exist. The installer never touches another program's.
5. **Everything is a file**, and the files are the record. A program's database is an index that can be rebuilt from its files where that is possible.

`/srv` is the place the Linux filesystem standard (FHS) gives to "data for services provided by this system". It is empty on a fresh Ubuntu. ZFS sets each dataset's mount point, so the paths are the same on every server whatever the pool is called.

## 2. The standard datasets

| Dataset | Path | Holds | Settings | Snapshots |
|---|---|---|---|---|
| `<pool>/<app>` | `/srv/<app>` | nothing directly: the parent | `atime=off` | |
| `<pool>/<app>/config` | `/srv/<app>/config` | the program's settings, lists, keys, and a copy of its system files (§5) | default | with `db` |
| `<pool>/<app>/db` | `/srv/<app>/db` | its database, alone | `recordsize=16K`, `compression=lz4` | hourly: the restore points |
| `<pool>/<app>/logs` | `/srv/<app>/logs` | its daily log files | `compression=lz4` | none |
| `<pool>/<app>/event_folder` | `/srv/<app>/event_folder` | what it publishes to others and accepts from them (`docs/event-folder.md`) | `acltype=posixacl`, `xattr=sa` | none |

Snapshots are taken by the program's installed timer, named `<app>-auto-…`. A program never destroys a snapshot it did not make.

## 3. A program's own data

Beside the standard datasets, a program adds what its job needs. Each is one dataset, with settings that suit its data.

| Program | Its own datasets |
|---|---|
| Magvault | `mags` (the archive; `recordsize=1M`, ACLs on; daily snapshots, 7 kept), `proxies` (same), `custom_encode`, `cameras`, `encoders` |
| The Library | to be planned: an index, a proxy cache, its work area |
| MagPlay | none: it is a program others start, with no server data |
| MagStudio | the backup manager's settings and records, in its `config` and `db` |

Large media datasets use `recordsize=1M`; databases `16K`.

## 4. Shared exports (direction, not locked)

The owner's direction on 18 December 2026: a shared export point, with each program dropping into its own folder.

```text
<pool>/exports              → /srv/exports            one Samba share: "Exports"
<pool>/exports/magvault     → /srv/exports/magvault   Magvault's whole-mag exports (Magvault D35, D38)
<pool>/exports/library      → /srv/exports/library    the Library's clip exports
```

- `<pool>/exports` is the one family-level dataset. The first program to install creates it. Nothing writes in it directly.
- Each program creates and writes only its own `exports/<app>` dataset, with its own group for the people who may take from it (Magvault: `magvault-bins`).
- It is on the same pool as the media, so a program can export with a ZFS block clone: instant, no extra space, still a separate copy.
- Samba is set up by the server's admin (Magvault `docs/sop/samba-exports.md`). The program's own data, database and archive are never shared, by Samba or NFS.

**Open:** one share for all programs, or a share per program.

## 5. Outside the pool

Only what the operating system requires lives outside the pool, always with the same names:

| What | Where |
|---|---|
| The program | `/usr/bin/<app>`, `/usr/lib/<app>/` (helpers) |
| System settings | `/etc/<app>/`: the pointer to the config dataset and the helper's own settings, root owned |
| Health file | `/run/<app>/health` (`app-health/1`, Vitalstatistix `docs/app-health.md`), from systemd's `RuntimeDirectory=<app>` |
| Services | systemd units named `<app>-<part>.service` / `.timer` |
| Accounts and groups | the program's own account `<app>`; groups `<app>-<purpose>` (`magvault-readers`, `magvault-bins`, …) |
| Sudoers | one file, `/etc/sudoers.d/<app>`, for one root helper with the password every time |

**System files travel.** Each program keeps a copy of everything it puts outside the pool in its `config` dataset (Magvault D18). A restored pool can then rebuild the server.

## 6. After a restore

Every program provides one command that brings it back into agreement with its files after its datasets have been restored from a snapshot (Magvault: `magvault reconcile --after-restore`). The backup manager runs them in a fixed order: Magvault first, then the programs that read it.

## 7. Vitalstatistix: a standalone member

Vitalstatistix is the monitor: it has to keep working when the rest is broken. It also runs on machines that are not family servers: clients, other boxes, machines without ZFS. So:
- It follows the conventions that cost it nothing: the names in §5, the health-file convention (its own spec), and the design principles.
- It never depends on the family: not on `/srv`, ZFS, MagStudio or any other program.
- On a family server, data it keeps may sit under `/srv/vitalstatistix/`. That is optional.

## 8. Clients

A client (a field laptop, a logger's workstation) does not need ZFS. Programs keep their client data under the user's XDG folders (`~/.config/<app>`, `~/.local/state/<app>`, `~/.cache/<app>`), or under a configured staging path for media (Magvault's `staging`). The server layout above does not apply to clients.
