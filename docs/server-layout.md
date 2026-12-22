# Server layout

Status: **locked** 22 December 2026 by the owner (proposed 18 December 2026); §8's client folders stay open. A change from here on is the owner's decision. Every program in the family follows this on a server, so that nothing ends up scattered and the backup manager (PLAN §4) can work without knowing any program's insides.

## 1. The rules

1. **One parent dataset per program**, mounted at **`/srv/<app>`**. Everything the program keeps on the server lives under it.
2. **The same standard datasets in every program** (§2), with the same names, settings and snapshots. A program adds its own data datasets beside them (§3).
3. **Which pool.** The server has one main pool.
   - **Must** be on the main pool: every program's standard datasets (`config`, `db`, `logs`, `event_folder`) and `/srv/exports` (§4). One `zfs snapshot` command then catches every database and every config at one instant, so the programs agree after a restore (PLAN §4).
   - **Should** be on the main pool: a program's own data datasets (§3). One **may** sit on another pool when its size forces it (Magvault D17). The cost:
     - no instant ZFS block-clone exports from that pool, a normal copy instead;
     - in a full backup, that pool gets its own moment, not the main pool's.
4. **A program never writes into another program's tree.** It reads another program only through that program's `event_folder` and read groups (`docs/event-folder.md`). MagStudio's backup manager is the one exception, for snapshots only (§2).
5. **Each program installs itself** (owner, 18 December 2026). Its installer creates only its own datasets, accounts, groups and files, following this document, and adopts them if they already exist. The installer never touches another program's.
6. **Everything is a file**, and the files are the record. A program's database is an index that can be rebuilt from its files where that is possible.

`/srv` is the place the Linux filesystem standard (FHS) gives to "data for services provided by this system". It is empty on a fresh Ubuntu. ZFS sets each dataset's mount point, so the paths are the same on every server whatever the pool is called.

## 2. The standard datasets

| Dataset | Path | Holds | Settings | Snapshots |
|---|---|---|---|---|
| `<pool>/<app>` | `/srv/<app>` | nothing directly: the parent | `atime=off` | |
| `<pool>/<app>/config` | `/srv/<app>/config` | the program's settings, lists, keys, and a copy of its system files (§5) | default | with `db` |
| `<pool>/<app>/db` | `/srv/<app>/db` | its database, alone | `recordsize=16K`, `compression=lz4` | hourly: the restore points (below) |
| `<pool>/<app>/logs` | `/srv/<app>/logs` | its daily log files | `compression=lz4` | none |
| `<pool>/<app>/event_folder` | `/srv/<app>/event_folder` | what it publishes to others and accepts from them (`docs/event-folder.md`) | `acltype=posixacl`, `xattr=sa` | none |

**The program's own snapshots.** They are taken by the program's installed timer and named `<app>-auto-…`. A program's clean-up destroys only its own `<app>-auto-…` snapshots, never any other.

**The `db` dataset, in every program** (from Magvault D16):
- a snapshot every hour; 48 hourly and 30 daily kept;
- the program's dashboard shows amber when the newest is older than 2 hours, and red when it is older than 25 hours.
- The health file says nothing at amber. At red it carries one fixed problem line, `db snapshot too old` (owner, 20 December 2026). `app-health/1` has only `ok` and `problem`, and a problem line may not hold a time or a count.

A program's own data datasets set their own rule (§3).

**MagStudio's snapshots.** The backup manager (PLAN §4) may snapshot, send and receive every program's datasets.
- Its snapshots are named `magstudio-…`. It only ever destroys its own.
- It puts a ZFS hold (`zfs hold`) on the snapshot it needs as the base of the next incremental send. No clean-up can then delete it, an admin's included.

## 3. A program's own data

Beside the standard datasets, a program adds what its job needs. Each is one dataset, with settings that suit its data and its own snapshot rule. It should be on the main pool, and may sit on another pool when its size forces it (§1, rule 3).

| Program | Its own datasets |
|---|---|
| Magvault | `mags` (the archive; `recordsize=1M`, ACLs on; daily snapshots, 7 kept), `proxies` (same), `custom_encode`, `cameras`, `encoders` |
| The Library | to be planned: an index, a proxy cache, its work area |
| MagPlay | none: it is a program others start, with no server data |
| MagStudio | the backup manager's settings and records, in its `config` and `db` |

Large media datasets use `recordsize=1M`; databases `16K`.

Magvault's `mags` may sit on another pool (Magvault D17). Its mags never change after commit, and its after-restore step reconciles them, so a separate moment for that pool in a full backup is acceptable.

## 4. Shared exports (decided 22 December 2026)

The owner's direction on 18 December 2026, decided on 22 December 2026 (PLAN §2): a shared export point, one Samba share, with each program dropping into its own folder.

```text
<pool>/exports              → /srv/exports            one Samba share: "Exports"
<pool>/exports/magvault     → /srv/exports/magvault   Magvault's whole-mag exports (Magvault D35, D38)
<pool>/exports/library      → /srv/exports/library    the Library's clip exports
```

- `<pool>/exports` is the one family-level dataset. The first program to install creates it. Nothing writes in it directly.
- Each program creates and writes only its own `exports/<app>` dataset, with its own group for the people who may take from it (Magvault: `magvault-bins`).
- It is on the main pool (§1, rule 3). A program whose media are on the main pool too can export with a ZFS block clone: instant, no extra space, still a separate copy. From media on another pool, the export is a normal copy.
- Samba is set up by the server's admin (Magvault `docs/sop/samba-exports.md`). The program's own data, database and archive are never shared, by Samba or NFS.
- A program's export folder is outside its own tree (`/srv/exports/<app>`, not `/srv/<app>`). Its installer creates that dataset too, and the program's settings point there (Magvault: its `bins` root, from its Phase 9).

## 5. Outside the pool

Only what the operating system requires lives outside the pool, always with the same names:

| What | Where |
|---|---|
| The program | `/usr/bin/<app>`, `/usr/lib/<app>/` (helpers) |
| System settings | `/etc/<app>/`: the pointer to the config dataset and the helper's own settings, root owned |
| Health file | `/run/<app>/health` (`app-health/1`, Vitalstatistix `docs/app-health.md`), from systemd's `RuntimeDirectory=<app>`, registered in `/etc/stix/apps.d/<app>`. For a program with a service that stays running (below) |
| Services | systemd units named `<app>-<part>.service` / `.timer` |
| Accounts and groups | the program's own account `<app>`; groups `<app>-<purpose>` (`magvault-readers`, `magvault-bins`, …) |
| Sudoers | one file per root helper, `/etc/sudoers.d/<app>-<purpose>`, named like the helper (Magvault: `magvault-helper`), the password every time |

**Who writes a health file.** A program with a service that stays running on a server (Magvault's serve). The folder goes when the service stops, so a stopped service reads as "not updating", which is right. MagPlay writes none: it is a program others start. Vitalstatistix writes none: it is the monitor.

**A tool that only runs now and then** (MagStudio's backup manager) keeps its health file in its `logs` dataset, `/srv/<app>/logs/health`, and registers that path (owner, 20 December 2026). `/run/<app>/` from `RuntimeDirectory=` is removed when the run ends, and `/run` is emptied at every boot, so a file there would read as "not updating" between runs. Vitalstatistix's spec lets the file live anywhere. The file is mode 0644 and every folder above it lets others pass through, because stix reads it as `nobody`. The tool writes it at the end of each run, and registers a `max_age_minutes` that fits its schedule.

**More accounts.** A program may need more than one account (Magvault: `magvaultclient` for uploads, `magvaultreader` for reader keys, `mg_<label>` per key from its Phase 10). Each is the program's own, made by its installer and recorded in its system-file copy.

**System files travel.** Each program keeps a copy of everything it puts outside the pool in its `config` dataset (Magvault D18). A restored pool can then rebuild the server.

## 6. After a restore, or on a new server

Every program provides two commands:

1. **`<app> install --adopt`**: puts back its system files from the copy in its `config` dataset (§5). It resets ownership on its own datasets where the new machine's user and group numbers differ from the recorded ones (Magvault D19).
2. **Its after-restore command**: brings its database back into line with its files (Magvault: `magvault reconcile --after-restore`, Magvault D15).

The backup manager receives the datasets, then runs both commands for each program in a fixed order: Magvault first, then the programs that read it. Adopting stays inside each program, because each program installs itself (§1, rule 5). MagStudio never needs to know any program's accounts.

## 7. Vitalstatistix: a standalone member

Vitalstatistix is the monitor: it has to keep working when the rest is broken. It also runs on machines that are not family servers: clients, other boxes, machines without ZFS. So:
- It follows the conventions that cost it nothing: the health-file convention (its own spec) and the design principles.
- Its names are its own, as built and released (0.1.3), and stay:
  - the program and package are `stix`: `/usr/bin/stix`, `/usr/lib/stix/`, `/etc/stix/`;
  - the hub's account is `vitals`;
  - the collector runs from cron (`/etc/cron.d/stix`), not a systemd timer;
  - its data is in `/var/lib/stix/` and, on the hub, `/var/server-status/`; its role is in `/etc/default/stix`.
- It never depends on the family: not on `/srv`, ZFS, MagStudio or any other program.
- On a family server, data it keeps may sit under `/srv/stix/`. That is optional, and today it keeps nothing there. A hub holds no state worth a backup: it can be replaced by setting up another one (its design philosophy).

## 8. Clients

A client (a field laptop, a logger's workstation) does not need ZFS. Programs keep their client data under the user's XDG folders (`~/.config/<app>`, `~/.local/state/<app>`, `~/.cache/<app>`), or under a configured staging path for media (Magvault's `staging`). The server layout above does not apply to clients.

**Clients that share** (from Magvault D41, 20 December 2026; the folders below are still open). The client layout is MagStudio's to write.
- A client program follows the same rules as on the server: its own files only, and others read what it publishes.
- Magvault's client holds a copy of the published catalogue, its own pending requests (its outbox) and a proxy cache.
- A sister client on the same machine (the Library's, to come) reads Magvault's catalogue copy and proxy cache, and does not fetch its own.
- The client publishes where these are, as the server does (`share.txt`).
- MagPlay keeps only its window's size and its log, in `~/.local/state/magplay/`. It plays the local path its host gives it.

**Open:** the exact folders for the catalogue copy, the outbox and the proxy cache, and where a sister client finds `share.txt`. To be settled with Magvault's side before its Phase 8.
