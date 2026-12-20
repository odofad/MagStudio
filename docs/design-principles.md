# Design principles of the family

Status: proposed 18 December 2026. Taken from Magvault's design philosophy (`docs/design-philosophy.md` in `odofad/magvault`), keeping what every program shares. Each program may add its own principles; none may break these.

## 1. One program, one job
Each program does one job and does it completely. A feature that is not its job goes to the program whose job it is, or to a new one, listed in `docs/project-scope-features.md`. Magvault stays an archive; finding and watching footage is the Library's; machine health is Vitalstatistix's.

## 2. Files are the long-term record
A database is a fast index. The truth is in plain files a person can read: self-describing folders, text cards, checksum lists. If a database is lost, the files can still be understood and the database rebuilt.

## 3. Verify every copy
Every copy of irreplaceable data is checked against a hash taken when the data was first read. A mismatch is an error, never a warning.

## 4. Terminal-first, keyboard-driven
Every program can be used fully from a terminal with the keyboard. A mouse-first front end may come later, beside the terminal one, never instead of it. People type into fields and pickers, never commands into the program.

**Open (owner):** MagPlay is a window, not a terminal program. Proposed wording: a program that shows pictures (MagPlay) is keyboard-driven and is driven by a terminal program; it needs no terminal screen of its own.

## 5. Unix users, not application accounts
No program has its own logins. Programs run as their own system accounts; people and other programs are identified by Unix accounts and SSH keys. Root work goes through one root helper per program, with the sudo password every time. No passwords in files, logs or reports.

## 6. Opinionated where it matters, simple where it doesn't
A few hard rules keep the data consistent: names come from lists kept on the server, never typed freely where a list exists; a field that goes into a folder name is set at the start and never changed. Everything else is kept simple, with few options.

## 7. Low resource by default
Small proxies for watching; originals only when asked for. The programs run on modest hardware and off-grid setups.

## 8. Everything is a file
Settings are plain text. Logs are daily files. Programs talk to each other through files in each other's event folder (`docs/event-folder.md`), never through each other's databases. A person can `ls`, `cat`, `rsync` or query with `sqlite3` when the interface is down.

## 9. Safety through process
Warnings, confirmations and records protect the data; standard operating procedures that ship with the program tell people how to use it. Locks are used only where a mistake cannot be undone.

## 10. Phase by phase, always usable
Each phase leaves a working system, tested on real hardware. Nothing is left half-built.

## 11. The pool is the server
Everything a program keeps on a server lives on ZFS, under its own tree (`docs/server-layout.md`), with a copy of the few system files that must live outside. Moving the drives moves the system. ZFS carries integrity and snapshots; programs do not re-implement them. Clients do not need ZFS.

## 12. Standalone where it must be
A program that watches the others (Vitalstatistix) or that others start (MagPlay) must work without the rest of the family. It follows the conventions, and depends on none of the others.
