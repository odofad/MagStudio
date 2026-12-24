# Project scope features

Moved here from `odofad/database` on 18 December 2026; this is now its home. Updated on the move with Magvault's decisions of the same day (D35–D39), and on 20 December 2026 with D36, D41 and D42. Remote zmag stations were added on 21 December 2026 (section 8).

Features taken out of Magvault's plan on 18 December 2026, so that Magvault stays an archive: keep mags safe, findable and handed out. Each feature here is built as a sister project (Vitalstatistix, or another project of its own) that works **beside** Magvault, never inside it.

Each section keeps the design that was decided for Magvault (the `D` numbers are the decisions in Magvault's PLAN.md, `odofad/magvault`), with a note on what changes once it lives outside Magvault.

## Who covers what (18 December 2026)

| Feature | Covered by |
|---|---|
| Machine health over time: ZFS, SMART, load, memory, GPU, failed services, logins, updates (Magvault's dropped telemetry file, section 6) | **Vitalstatistix** (`odofad/Vitalstatistix`), built |
| Client status: online or not, last seen, IPs, ping (part of section 1) | **Vitalstatistix**: its Servers pane, for every machine that runs its collector |
| Client deploy, hardening, WireGuard gateway (rest of section 1) | No project yet. Vitalstatistix sets each machine up where it stands and never handles a password, on purpose; this does not belong in it |
| Workbees, transcripts, species tagging (sections 2–4) | No project yet: a media-processing sister project. `wildlife-pipeline/` in `odofad/database` (the photo catalogue) is the nearest start |
| Mouse-first desktop client (section 5) | No project yet |
| Library: search, playback, clip lists, editors, the client Library (section 7) | **The Library sister project** (not started), tying in with Magvault |
| Playback window: frame-accurate clip player that other programs drive (Magvault's Logging first, then the Library) | **MagPlay** (`odofad/MagPlay`), planned 18 December 2026, being built: Rust, FFmpeg, `wgpu` (Vulkan), protocol `magplay/1`. Shared by Magvault and its sisters |
| Remote zmag stations: a second server that holds zmags and does copies there (section 8) | No project yet |
| Family-wide rules (server layout, event folder, design principles), the backup manager for every program's data, the master menu | **MagStudio** (`odofad/MagStudio`), started 18 December 2026 |

## What a sister project can rely on

Magvault gives outside tools seven things. None of them needs code in Magvault for a new sister project:

| Interface | What it is | Where it is specified |
|---|---|---|
| Event files (D29) | Magvault writes one small file per event into its events folder (from Phase 8 `event_folder/events/`, MagStudio `docs/event-folder.md`) (mode 0640, group `magvault-scripts`). Events: `mag-committed`, `proxies-done`, `mag-logged`, `zmag-copy-done`, `mag-pulled` (D36), `export-started`, `problem` (`encode-failed`, `copy-failed`, `integrity`, `drive-failing`, `path-down`). Planned with Phase 8: `mag-claimed`, `mag-released`, `claim-expired`, `claim-cleared` (D41), `export-done`, `export-removed` (D38). Each carries the mag and its paths. Magvault never runs a script and never waits for one. | magvault `docs/formats.md` (`magvault-event/1`), PLAN.md D29 |
| Import files (D31) | The only way back in. A sister writes a strict file into the `imports:` folder (`magvault-import/1`), naming a mag, items and values (`animal` from the species catalogue; `behaviour` and `tag` were dropped by D39) with a confidence. A person applies it in Logging: values are only added, never replace what a person logged. | PLAN.md D31 |
| The command line | Every screen action has a `magvault` command (`magvault help`), for reading status and sending requests. | magvault `docs/tui-cli-parity.md` |
| Read access (D36) | A program's account in `magvault-readers` reads mags, proxies and exports read-only (ACL), and a published catalogue (`magvault-catalogue/1`) instead of the live database. A remote program copies the same files with read-only rsync over SSH (on the owner's go). | magvault `docs/app-access.md` |
| Requests and answers (D42) | From Phase 8: a program with the right writes a request file into its own `event_folder/inbox/<sender>/` (built: a request for a cold mag, `mag-pull`, D36) and reads the answer in `answers/<sender>/`. Applied by rule, not by a person. | PLAN.md D42, MagStudio `docs/event-folder.md` §5–6 |
| Claims (D41) | From Phase 8: `event_folder/claims/` says who is logging which mag. Readers read it directly. | PLAN.md D41 |
| Plain files | Mags (`YYYYMMDD_<uuid>/`; from Phase 7 `YYYYMMDD_<Location>_<Camera>_<Kind>_<uuid>/`, D37, D40: read the date from the front and the UUID from the end), `magcard.txt` (manifest and logging), ASC MHL, the 320p proxies under `proxies/`, export cards. A sister reads them; it never writes into Magvault's roots. | PLAN.md D23, "Directory layout (locked)" |

Read-only access for scripts and programs is Magvault D36 (proposed): the group `magvault-readers`, and for a program on another machine a reader key with read-only rsync (on the owner's go).

## 1. Clients and Connections (was D22, Magvault Phase 10)

*Covered:* status and ping by Vitalstatistix; deploy, hardening and the gateway by no project yet.

Magvault keeps footage moving between machines, but the core never depended on this: ingest, logging, Library, exports and zmags work without it, and a client can be set up by hand.

**Client terminal** (two parts: Clients and Gateway)
- A client is a **key pair plus a WireGuard slot**, not a machine. Each shows its label, connected or not, and its ping, checked slowly. Details: last handshake, allowed IP, key fingerprint.
- Each client is a plain-text file (`clients/<label>.client`: label, key fingerprint, WireGuard slot, role note).
- Add, revoke, re-pair and deploy are logged.

**Deploy client** (an action next to each client)
- The operator gives the IP, a username and its password. The password is used for this deploy only: never stored or logged.
- On first connect the client's SSH host key fingerprint is shown and the operator confirms it.
- The deploy script runs over SSH: adds the PPA and installs Magvault with `apt` (the client needs internet), creates the client's local account, installs the key and the config, sets up WireGuard.
- **Keys:** the deploy makes the client's key pair and its WireGuard key, pushes them, and does not keep the private keys. It keeps the public keys. The public key goes to Magvault with `magvault keys add <label> -` (on stdin).
- **Hardening is automatic.** The operator is told before the deploy starts what will happen; nothing is asked:
  - password SSH login is turned off, **after** key login has been tested and works;
  - the firewall allows only SSH and WireGuard;
  - security updates stay on;
  - no root login;
  - the console logs in and the Magvault UI opens straight after the login (the OS login is the lock).
- A desktop gets a terminal that opens Magvault after login. No desktop is installed on a server.
- Every file the deploy pushes is hash-checked on the client.

**Gateway (WireGuard)**
- Deploy gateway: the operator gives a VPS's IP, username and password (used once). The tool installs WireGuard, makes the gateway keys, writes a hardened config (key only, firewall for SSH and the WireGuard port), starts it and backs the config up (its private key at mode 600).
- If a gateway is already active (talking and pinging), it asks the operator to change the DNS address first. Clients reach the gateway by domain name by default; without WireGuard, a client can be given an IP and port.
- **Alive check:** after a new config, the server's peer must complete a handshake within 60 s, or the gateway goes back to its last-known-good config.
- **Key rotation** (for a leak) makes new gateway keys and pushes the new public key to every client as part of the rotation.
- Moving the VPS: change the address on the domain, deploy the gateway on the new machine; the config comes back from its backup.
- SSH stays the trust layer inside the tunnel; the gateway cannot read Magvault traffic.

**Client backup:** a client keeps its config locally (no ZFS). It is restored by deploying it again.

**Commands** (as decided for Magvault, D10a; the sister picks its own names): `clients list|add|revoke|deploy <label>`, `gateway deploy|rotate|status`.

**Outside Magvault:**
- It needs root on the server and on each client (packages, firewall, sshd). That is the reason it is not in Magvault: Magvault's only root path is its one sudo helper, password every time.
- Magvault's Key module loses its USB export in Phase 10 either way. Until this project exists, `magvault keys generate <label> --out <file>` (or printed to a pipe) is the key handover.
- It must agree with Magvault's one system user per key (D32): a key added for a client creates `mg_<label>` on the server through Magvault, not through this project.
- Security review of the design before it is built (it was a Magvault phase-gate item).

## 2. Workbees (was D13, Magvault Phase 11)

*Covered:* no project yet.

A workbee is a machine that runs jobs one at a time. It owns neither the database nor the mags.

- The queue lives with whoever owns the work. A workbee claims the next job it may run, does it, returns the result and marks it done. Never more than one at a time.
- A claimed job has a **lease**: the workbee reports every 30 s while it works. After **5 minutes** with no report the job is queued again (the lease does not limit how long a job may run). A job that fails or is lost **3 times** is marked failed and logged.
- It connects over SSH with a restricted key. It fetches what it needs and returns the result through a spool, never straight into a database.
- Fetched sources and returned results are **hash-checked**, as every copy is. The receiver checks a result (hash, expected format) before accepting it.
- Transcripts and species tagging (SpeciesNet) use the same loop.

**Outside Magvault:**
- Jobs start from Magvault's event files (`mag-committed`, `proxies-done`), not from Magvault's queues. Magvault's encoder stays local on the server and is not offloaded.
- Results that belong in Magvault's Logging come back only as import files (D31), applied by a person.
- The workbees read proxies or originals through the read-only access above.

## 3. Transcripts (was D14, Magvault Phase 11)

*Covered:* no project yet.

- A transcript is a **plain-text file**: `transcripts/<mag folder>/<clip number>.txt`, indexed by the project's own database (clip, language, model, created). The mag folder is never touched.
- If the index is lost, it is rebuilt from the files.
- A transcript job is run by a workbee (section 2), started from Magvault's `proxies-done` event (the 320p proxy carries the original audio channels).

**Outside Magvault:**
- Magvault's search does not find words spoken in a clip: the sister project keeps the text and its search. This was the cost of moving transcripts out on 18 December 2026.
- What fits Magvault's fields (tags, people) can be offered as an import file.
- Clip numbers come with Magvault's Phase 7 (D9: fixed per mag, never reused). Until then a transcript is named by the clip's path in the mag.
- Magvault's directory layout no longer has a `transcripts` root.

## 4. Species tagging (SpeciesNet)

*Covered:* no project yet; `wildlife-pipeline/` in `odofad/database` is the photo side.

Already outside Magvault in the plan (D29, D30, D31): SpeciesNet on the CUDA machine (eagle) reacts to `proxies-done`, decides from the event's project whether it wants the mag, and offers animals as an import file within Magvault's fixed species catalogue (D39). See also `wildlife-pipeline/TECHNICAL.md` in `odofad/database` (the photo catalogue).

Open in Magvault: Courage confirms which SpeciesNet release and list file `species.txt` is made from, and how its names map to the stored spelling (D28).

## 5. Mouse-first desktop client (was Magvault Phase 12)

*Covered:* no project yet.

- A standalone mouse-first application (egui/Vulkan or similar).
- It drives Magvault through the command line and the gate, as the terminal client does. Magvault's terminal version stays complete on its own (Magvault design philosophy §4).

## 6. Telemetry file (dropped from Magvault 18 December 2026)

Magvault planned a status file: live numbers in `/dev/shm`, a copy to disk every 30 minutes, for the server dashboard (encoder queue, ZFS health of the working datasets and the zmags). It was never written, and Magvault dropped it: every number it was to hold has a live source (the database, serve's heartbeat, `zpool status`), and drive or path trouble already goes out as `problem` events.

**Covered by Vitalstatistix:** the Magvault server runs stix's collector like any other machine, so its ZFS, SMART, load, memory, failed services (`magvault-serve.service` included) and logins show in stix with 12 samples of history. Magvault keeps its own live screens for what only it knows: the encoder queue and each zmag's drives.

**With stix's app checks:** Magvault's own problems (serve down, a failed encode or copy, an integrity error, a failing zmag drive) reach stix's problem list through an app check that reads a health file serve writes. See the stix team's "Stix app checks specification" and Magvault's reply, `stix-reply-app-checks.md`.

## 7. The Library sister project (moved out of Magvault 18 December 2026)

Magvault's Library became a basic file manager (Magvault decision D35): browse projects and mags, a basic search over logged fields that finds mags, move and copy mags between projects, push to zmag, and export whole mags as ingested, by the admin, into a named folder. Everything about **finding and watching footage** and **choosing clips** moves here. Most of it was designed for Magvault; some of it was built and is removed from Magvault in its Phase 8.

**Moved here**

- **Clip lists for editors** (was built in Magvault, Phase 3): an export list of single clips, each with optional in and out points (`mag_folder | original_filename | source_path | in | out`), clips added one at a time, the list kept as a card beside the export and backed up on every change. In Magvault the clip-level export request (`export-add` for one clip) and `magvault exports add` are removed.
- **Editors** (was D12): an editor is a person with their own key who browses, searches, plays 320p proxies, builds clip lists, sees their status and gets the finished files, from their own machine.
- **The client Library** (was built in Magvault): projects, mags and clips read from the server through Magvault's gate (`library-projects`, `library-mags`, `library-clips`, `library-export(s)`), a local cache of 320p proxies with a pull action (rsync through the gate), proxy state per clip (local / missing / pulling), offline browsing of recently synced mags and offline lists sent when connected.
- **Playback** (was Magvault's "Media playback", planned for Phase 8; now **MagPlay**, `odofad/MagPlay`, which the Library drives as Magvault's Logging does). The old design: mpv driven over IPC; the 320p (and HQ) proxies at their exact frame rate with every original audio channel; audio through PipeWire, ALSA as a fallback; video through the kitty graphics protocol or sixel where the terminal has it, audio and a status line over plain SSH; quick temporary local proxies for one mag when offline. Camera originals are never used for casual playback.
- **Search and sorting** (was D7): two tabs (by project; by mag, every mag once, newest shoot day first, with camera, FPS, projects, logged count and state); `/` quick filter as you type; `f` advanced search over logged data (every Logging field, description words, tags, camera, project, a date range, minimum stars, slow motion, with OR / AND), results per clip, Enter plays, `a` adds to a clip list, `g` goes to the clip's mag. Searches from a client are answered by the server; the client never holds a copy of the logging data.
- **Pictures in the Library** (was part of D30): a filter on a mag's items (All / Video / Photos), a photo's preview shown, a video's 320p played, clip lists mixing both.
- **Transcript search** (with section 3): finding spoken words, which Magvault's search does not do.

**What Magvault keeps for it**

- The files: each mag folder with `magcard.txt` (manifest and logging; projects and mag names from Magvault's Phase 7, the new logging fields from its Phase 8) and its ASC MHL; the 320p proxies and photo previews under `proxies/`, made for every committed mag.
- Event files: `mag-committed`, `proxies-done`, `mag-logged`, and `mag-projects-changed` from Magvault's Phase 7, to keep an index current.
- The gate's read-only `library-*` answers (versioned: `magvault-library-mags/2`, …) for live state such as warm or cold.
- Whole-mag exports by the admin (`magvault exports`), and the cold pull-back from a zmag before them.

**How it reads Magvault:** through Magvault's read access for other apps (`docs/app-access.md` in `odofad/magvault`, D36, proposed 18 December 2026): an account in `magvault-readers`, read-only by ACL; the published catalogue (`magvault-catalogue/1`, a SQLite file replaced whole, opened immutable) instead of Magvault's live database, whose schema changes with Magvault's phases; mags and proxies read and copied straight from their folders and verified against the SHA-256. Its own index is rebuilt from the catalogue at any time.

**Samba and end users** (owner, 18 December 2026; Magvault D38): the archive is never on Samba. The Library's end users get clips through **its own drop folder**, never Magvault's archive: `/srv/exports/library` in the shared export point (MagStudio `docs/server-layout.md` §4, the direction, not locked). Its server side pulls originals for its exports through Magvault's read access (D36): directly when it runs on the Magvault machine, over read-only SSH when it runs on a remote proxy machine. The Library is expected to be split into a client for end users and a server side, next to Magvault or on a remote proxy machine. Not planned yet. On a server it follows MagStudio's server layout: `/srv/library/` with the standard datasets.

**Open:**
- The client and server split, and where the server side runs (the Magvault machine or a remote proxy machine, and what that machine holds: proxies only, or originals too).
- How an editor's clip list becomes files. Either the sister copies the clips itself from the mag folders (read-only access), or it asks the admin for a whole-mag export.
- Whether it serves clients over Magvault's gate, or over its own connection with its own keys.

## 8. Remote zmag stations (was Magvault Phase 12, moved out 21 December 2026)

*Covered:* no project yet.

The owner moved this out of Magvault on 21 December 2026. Magvault keeps its zmags on the server it runs on; a second station is a sister project.

**The design Magvault had** (its PLAN.md "Remote zmag station"; moved from Phase 6 to Phase 12 on 16 December 2026):
- A second server runs a zmag manager of its own.
- It connects to the Magvault server over SSH, with keys only.
- It reports its zmags, receives copy and restore jobs, does the transfers on its side, and updates the central database.
- The operator sees its zmags as more zmags.

**What changes outside Magvault**
- It never writes Magvault's database. It reports through the event folder's requests and answers (D42) and reads with read access (D36), as every sister does.
- Magvault already records a zmag's station (`zmags.station`: `local`, or a station's name) and shows a remote station's zmag as status only. Copies, imports, ejects and pool actions stay local to the Magvault server. How a station tells Magvault about its zmags and the copies it holds (a request kind, D42) is still to be designed.
- Cold pull: when no mounted zmag holds a copy, Magvault's cold pull waits as `dock_needed`, naming a zmag that holds one. A station could answer it by copying the mag back.

**Open:**
- Whether mags travel over the network (rsync over SSH, read-only on Magvault's side) or the drives travel.
- How a station's copies are verified, and whether they count toward Magvault's rule that a mag is evicted only with verified copies on two different zmags.
- Which machine runs it, and who.
