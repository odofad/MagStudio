# The event folder

Status: proposed 18 December 2026. The name is the owner's.

How a program in the family publishes data to other programs, and accepts data back. One folder per program, `/srv/<app>/event_folder`, its own dataset (`docs/server-layout.md` §2). Everything that crosses a program's border, in or out, goes through it. Nothing else of a program is read or written by another.

## 1. Rules

1. **The owning program writes everything in it**, except `imports/`, the one place others may write.
2. **One subfolder per purpose and audience**, each with its own group. Permissions decide who reads what. A program can publish the same data at several levels: one copy for general readers, a fuller one for a trusted program.
3. **Files only.** No sockets, no servers. A reader that wants something reads a file. A reader on another machine copies the files (read-only rsync over SSH, with a key that allows only the folders it needs).
4. **Atomic.** A file appears whole or not at all: written to a hidden temporary name in the same folder, synced, then renamed. A reader never sees half a file.
5. **Versioned formats.** Each file starts with `format: <app>-<thing>/<N>`, or is a SQLite file with a `meta` table naming its format. Within `/N` things may be added, never removed or changed in meaning.
6. **Readers ignore what they don't know**: unknown files, keys and columns.
7. **Never a reader's state.** A program does not keep a reader's progress or wait for a reader. Readers track what they have seen themselves.

## 2. Layout

```text
/srv/<app>/event_folder/
  events/        <app>-scripts    one file per event: what happened (outgoing)
  imports/       <app>-scripts    files from other programs: suggestions (incoming; a person applies them)
  readers/       <app>-readers    published data for any reading program (e.g. a database copy)
  <program>/     <app>-<program>  published data for one trusted program, at its level
  health         → /run/<app>/health   a link, for finding it (optional, open)
```

Magvault's, as planned:
- `events/`: Magvault D29;
- `imports/`: D31;
- `readers/`: the catalogue `magvault-catalogue/1` without people's names, and `share.txt`;
- `library/`: a fuller catalogue for the Library.

See Magvault D36 and `docs/app-access.md`.

## 3. Events

- One small text file per event, named `<YYYYMMDDTHHMMSSZ>-<seq>-<event>.txt`, kept 30 days.
- Each event file names what happened and the paths involved.
- A reader lists the folder, handles the files newer than the last one it handled, and remembers that name.

## 4. Imports

- Another program writes a strict file into the owner's `imports/`. Each is in its own sandbox: the folder is sticky and group-writable, so a writer can change only its own files.
- The owner checks every line against its own lists and never trusts the content.
- **A person applies an import.** Imports only add, never replace what a person entered.
- An applied import, or one older than 30 days, is deleted.

## 5. Published data

- A database is never read live by another program: its schema is the owner's and changes with the owner's phases, and a reader could lock it. The owner publishes **a copy at a stable, versioned schema** instead.
- The copy is rebuilt within seconds of a change and replaced whole. Readers open it read-only and immutable (`mode=ro&immutable=1`), so they take no locks.
- Large data, such as media, is not copied into the event folder. The published data gives paths, and the reader reads the files where they are, through a read group with a read-only ACL (Magvault D36).

## 6. Open (owner)

- Whether `imports/` sits inside the event folder, being the one place others write, or in its own dataset beside it. (Proposed: inside.)
- Whether the event folder holds a link to the health file. (The health file itself stays in `/run/<app>/health`, as Vitalstatistix's locked spec requires.)
