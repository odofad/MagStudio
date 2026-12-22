# The event folder

Status: **locked** 22 December 2026 by the owner (proposed 18 December 2026). The name is the owner's. A change from here on is the owner's decision.

How a program in the family publishes data to other programs, and accepts data back. One folder per program, `/srv/<app>/event_folder`, its own dataset (`docs/server-layout.md` §2). Everything that crosses a program's border, in or out, goes through it. Nothing else of a program is read or written by another.

## 1. Rules

1. **The owning program writes everything in it**, except `imports/`, each sender's own `inbox/<sender>/` and the creating of a claim in `claims/` (§8). These are the only places others may write.
2. **One subfolder per purpose and audience**, each with its own group. Permissions decide who reads what. A program can publish the same data at several levels: one copy for general readers, a fuller one for a trusted program and the owner's own clients (§7).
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
  inbox/<sender>/                 requests from one sender (incoming; the owner applies them by rule, §5)
  answers/<sender>/               the owner's answer to each of that sender's requests (outgoing)
  claims/                         one file per claimed thing: who is working on it (optional, §8)
  readers/       <app>-readers    published data for any reading program (e.g. a database copy)
  <program>/     <app>-<program>  published data for one trusted program and the owner's clients, at its level
```

`imports/` is inside the event folder, the one place others write besides their inboxes and claims (owner, 22 December 2026). The folder holds no link to the health file: Vitalstatistix finds it by its registration (`docs/server-layout.md` §5).

Magvault's, as planned:
- `events/`: Magvault D29;
- `imports/`: D31;
- `inbox/` and `answers/`: D42;
- `claims/`: the claimbox, one file per claimed mag (D41);
- `readers/`: the catalogue `magvault-catalogue/1` without people's names, and `share.txt`;
- `library/`: a fuller catalogue for the Library and Magvault's own clients.

See Magvault D36, D41, D42 and `docs/app-access.md`.

## 3. Events

- One small text file per event, named `<YYYYMMDDTHHMMSSZ>-<seq>-<event>.txt`, kept 30 days.
- Each event file names what happened and the paths involved.
- A reader lists the folder, handles the files newer than the last one it handled, and remembers that name.

## 4. Imports

- Another program writes a strict file into the owner's `imports/`. Each is in its own sandbox: the folder is sticky and group-writable, so a writer can change only its own files.
- The owner checks every line against its own lists and never trusts the content.
- **A person applies an import.** Imports only add, never replace what a person entered.
- An applied import, or one older than 30 days, is deleted.

## 5. Inboxes and answers

From Magvault D42 (18 December 2026). An import is a suggestion that a person applies. A request in an inbox is applied by the owner **by rule**, and gets an answer.

- **`inbox/<sender>/`**: one sender's requests. **`answers/<sender>/`**: the owner's answer to each one.
- **`<sender>`** is the folder name. It is one of:
  - a client's key label (the gate writes only to that key's folder);
  - a program's account;
  - a fixed role, such as `producer` or `admin`.
- **The sender comes from the folder or the file's owner, never from the content.**
- A folder for privileged actions is writable only by the owning program's own account.
- Bulk data, such as uploaded media, does not go through the inbox. (Magvault's card uploads stay on its `mags` dataset.)

## 6. The inbox drop format

The same for every program. Each program keeps its own actions and fields.

**A request**
- One request is one UTF-8 file, `<request id>.req`. The id is a random UUID.
- It is written as `.tmp`, then renamed (§1, rule 4).
- One `key: value` per line, in this order:
  1. `format: <app>-request/<N>`;
  2. `seq:` the sender's running number. The owner applies a sender's requests lowest first;
  3. `request_id:`;
  4. `action:`;
  5. then the action's fields.
- A repeatable field takes one line per value, in order.
- A field that changes a shared value sends its id, never its name.

**The answer**
- `<request id>.result` in `answers/<sender>/`.
- Its lines: `format: <app>-outcome/1`, `status:`, and `message:`.
- `status:` is one of three words (the third from Magvault D45, 19 December 2026):
  - `ok`: done;
  - `refused`: the request broke a rule. The sender can change it;
  - `failed`: not the sender's fault (a disk, a tool, a database busy for minutes).
- A reader takes any word but `ok` as not done, and shows the message. So a word can be added within `/1`.
- The request file is removed once it is answered.

## 7. Published data

- A database is never read live by another program: its schema is the owner's and changes with the owner's phases, and a reader could lock it. The owner publishes **a copy at a stable, versioned schema** instead.
- **Two levels** (Magvault D42):
  - a general copy in `readers/`, with no names of people;
  - a fuller copy for a trusted program and the owner's own clients (Magvault: `library/`).
- The lists that clients pick from (value lists, people, locations, species, claims) travel as tables in the copy.
- The copy is rebuilt within seconds of a change and replaced whole. Readers open it read-only and immutable (`mode=ro&immutable=1`), so they take no locks.
- Large data, such as media, is not copied into the event folder. The published data gives paths, and the reader reads the files where they are, through a read group with a read-only ACL (Magvault D36).

## 8. Claims

From Magvault D41 (20 December 2026). Optional: for a program where one person at a time works on a thing (Magvault: one logger per mag).

- **`claims/`** holds one file per claimed thing, `<name>.claim` (`<app>-claim/<N>`): who holds it, since when, and until when.
- **The filesystem is the referee.** A claim is made by creating its file only if it does not exist yet. The first wins. Claims work while the owning program is stopped.
- **A claim is a lease.** It runs out by the server's clock, never a client's. The holder renews it while it works.
- The owner applies a change that needs a claim only from the claim's holder. It only reads the claim file.
- Clearing a claim by hand is deleting its file.
- Reading programs read `claims/` directly; the published copy carries the claims too (§7).

Magvault's lease is 4 hours by default, renewed every 15 minutes; expired files move to `claims/expired/`.

## 9. Decided at the lock (owner, 22 December 2026)

- `imports/` sits inside the event folder, not in a dataset of its own.
- No link to the health file. The health file stays in `/run/<app>/health`, as Vitalstatistix's locked spec requires, and is found by its registration.
