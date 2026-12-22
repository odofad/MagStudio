# MagStudio plan

Written 18 December 2026, when the repository was created. This plan is the record: when the owner decides something, it is written here with its date.

## 1. Purpose

Several programs, each with one job, run on the same servers (Magvault, MagPlay, Vitalstatistix, the Library to come). Without a shared plan each one would put its files, accounts and services wherever it liked. MagStudio holds the rules they share, then the tools that work across all of them.

The owner's words on 18 December 2026: "I don't want files all over the place." And: MagStudio keeps "all the docs and guides that keep the family together", and is later used "to build a master menu to tie everything together".

## 2. Decided

| Date | Decision |
|---|---|
| 2026-12-18 | MagStudio is the family's home repository: shared documents first, then the backup manager, then the master menu. |
| 2026-12-18 | Every program in the family lives next to Magvault and keeps its data in **the same structure** (`docs/server-layout.md`). |
| 2026-12-18 | **Each program installs itself**: it creates only its own datasets, accounts and files, following `docs/server-layout.md`. There is no shared installer. |
| 2026-12-18 | Exports: a **shared export point** with a folder per program is the direction (owner: "maybe a shared export point but things drop in different subfolders"). Not locked. |
| 2026-12-18 | Published data between programs goes through each program's **`event_folder`** (the owner's name). |
| 2026-12-18 | The project list (`project-scope-features.md`) moves here from `odofad/database`. |
| 2026-12-20 | A tool that only runs now and then (the backup manager) keeps its health file in its `logs` dataset, `/srv/<app>/logs/health`, not in `/run` (`docs/server-layout.md` §5). |
| 2026-12-20 | An old `db` snapshot: the health file says nothing at amber, and one fixed problem line, `db snapshot too old`, at red (`docs/server-layout.md` §2). |
| 2026-12-20 | "Terminal-first" for a program that is a window (MagPlay): keyboard-driven, driven by a terminal program, no terminal screen of its own (`docs/design-principles.md` §4). |
| 2026-12-22 | Shared exports: one family dataset and one Samba share, "Exports", with a folder (dataset) per program, each program writing only its own (`docs/server-layout.md` §4; open point 5). |
| 2026-12-22 | `docs/server-layout.md` and `docs/event-folder.md` are **locked** (owner, after review). At the lock: one sudoers file per root helper, `/etc/sudoers.d/<app>-<purpose>` (Magvault keeps `magvault-helper`; the owner asked for the best method); a program's export dataset is outside its tree, made by its own installer; `imports/` inside the event folder; no link to the health file there. The client folders (open point 11) stay open. |

## 3. Stages

**Stage 1: the documents.** Settle and lock:
- `docs/server-layout.md`;
- `docs/event-folder.md`;
- `docs/design-principles.md`.

Each program's own plan then points to them (Magvault's D17, D29, D31, D36 and D38). A document is locked when the owner says so. Until then it is "Proposed".

**Stage 2: the backup manager.** The first real feature. See section 4.

**Stage 3: the master menu.** One screen that shows the family's programs on this machine, their health (from their health files) and opens each one. Its design comes after stage 2; nothing about it is decided yet.

## 4. The backup manager (proposed 18 December 2026)

Export and import of the whole family's data, built on ZFS, and possible because every program uses the same layout. MagStudio does not need to know a program's insides: only the layout.

**One moment for every program, on the main pool.** Every program's standard datasets are on the main pool (`docs/server-layout.md` §1, rule 3). They are snapshotted in one `zfs snapshot` command, which is atomic. All databases and configs are captured at the same instant, so after a restore the programs agree with each other (the Library's index matches Magvault's catalogue). Each SQLite database is restored as after a power cut, which SQLite handles safely.

A program's data dataset on another pool gets that pool's own moment in a full backup. For Magvault's mags this is acceptable: they never change after commit, and the after-restore step reconciles them.

**Its snapshots.** Named `magstudio-…`; MagStudio only ever destroys its own. It holds (`zfs hold`) the base of the next incremental send, so no clean-up can delete it (`docs/server-layout.md` §2).

**Two kinds of backup**

| Kind | What | Size | When |
|---|---|---|---|
| **State** | every program's `config` and `db` datasets | small (GB) | often: on a schedule, and before an upgrade |
| **Full** | state plus the data datasets (Magvault's `mags` and `proxies`, the Library's index, …) | large (TB) | rarely: moving to new hardware, a standby server |

Magvault's mags are already protected by its zmags. A full backup is not a replacement for them.

**Targets**
- A **backup drive**: a USB drive or small pool with ZFS. `zfs send` / `zfs receive`, incremental after the first, checksummed.
- **Another server** over SSH: the same sends, keeping a standby an hour or a day behind.
- A **file**: a send stream saved on any disk. The last resort: simple to carry, all-or-nothing to restore.

**Restore (import)**
1. MagStudio receives the datasets onto the pool.
2. For each program in a fixed order, Magvault first, it runs:
   1. `<app> install --adopt`: the program puts back its system files and resets ownership on its own datasets (Magvault D19);
   2. the program's **after-restore command** (Magvault: `magvault reconcile --after-restore`, Magvault D15).

`docs/server-layout.md` §6 makes both commands part of what each program provides. MagStudio never needs to know any program's accounts.

**System files travel with the data.** Each program keeps a copy of its system files (sshd blocks, sudoers rules, units, accounts and groups) in its own `config` dataset, as Magvault already plans (Magvault D18). A backup then carries everything needed to rebuild the server.

**Root work.** Sends, receives and snapshots need root. MagStudio has its own root helper, with the sudo password every time, like Magvault's. It writes a health file (`/srv/magstudio/logs/health`, `app-health/1`; decided 2026-12-20, because it only runs now and then). A missed or failed backup is a problem line there, so Vitalstatistix reports it.

**Nothing moves from Magvault.** Magvault's system-file copy (D18) and adopting a moved pool (D19) stay in Magvault, because each program installs itself (decided 2026-12-18). Every program provides the same adopt step (`docs/server-layout.md` §6), and MagStudio only runs it. (Proposed by Magvault's side, 18 December 2026; this replaces the earlier proposal to move D18 and D19 here.)

## 5. Open points (for the owner)

1. **Backup scope to start:** state backups only, or full backups from the beginning?
2. **Backup targets:** a backup drive, a second server, or both? Is there a second server?
3. **Automatic:** state backups on a schedule (daily, and before every upgrade), or only when started by hand?
4. **Magvault's D18 and D19:** keep them in Magvault, with every program providing `<app> install --adopt`, and MagStudio only running it (proposed, §4)? This replaces the earlier proposal to move them to MagStudio.
5. *Decided 2026-12-22 (§2):* shared exports, one share with a folder per program.
6. *Decided 2026-12-22 (§2):* the event folder, locked: imports inside, no health link.
7. **The master menu:** where it runs (the server console, clients, both), and whether it is a terminal screen like Magvault's.

Added 20 December 2026, from the audit of the family's documents:

8. *Decided 2026-12-20 (§2):* the health file of a tool that only runs now and then.
9. *Decided 2026-12-20 (§2):* old `db` snapshots in the health file.
10. *Decided 2026-12-20 (§2):* "terminal-first" and MagPlay.
11. **The client layout:** the folders for Magvault's catalogue copy, outbox and proxy cache, and where a sister client finds them (`docs/server-layout.md` §8). Magvault D41 leaves this to MagStudio.
12. **Packaging:** is `ppa:odofad/stable`, which Vitalstatistix installs from today, the one PPA for the whole family? Magvault says "a PPA" (its D21) and MagPlay "Magvault's PPA". MagPlay's binary package is GPL version 3 or later; the others are Apache 2.0.
13. **Backups before alpha:** Magvault D43 says backups matter once elever holds real data. Points 1 to 3 decide what stage 2 builds first.
