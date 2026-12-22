# MagStudio

The home of the Magvault family: the documents and guides that keep its programs working the same way on the same servers, and later the tools that tie them together.

Each program in the family does one job and lives in its own repository. MagStudio holds what they share: where each one keeps its files, how they publish data to each other, the design principles they follow, and who covers which feature. Later it will hold a **backup manager** for the whole family and a **master menu** that opens each program.

**Status:** started 18 December 2026. Documents first; nothing built yet. See [PLAN.md](PLAN.md).

## The family

| Program | Repository | Job | State |
|---|---|---|---|
| **Magvault** | `odofad/magvault` | The camera-media archive: ingest cards, keep mags safe on ZFS and zmags, log the absolutes, export whole mags | Phases 0–5 built |
| **MagPlay** | `odofad/MagPlay` | A light, frame-accurate video player that other programs drive (protocol `magplay/1`) | Being built: milestone M1 (video) |
| **Vitalstatistix** (stix) | `odofad/Vitalstatistix` | Machine health and app health for every machine; a **standalone member** (see `docs/server-layout.md`) | Built: 0.1.3 |
| **The Library** | not started | Finding and watching footage, clip lists, editors; a client for end users and a server side | Not planned yet |
| **MagStudio** | `odofad/MagStudio` | This: the shared documents, then the backup manager and the master menu | Documents |

Features still without a home are listed in [docs/project-scope-features.md](docs/project-scope-features.md).

## The documents

| Document | What it settles | State |
|---|---|---|
| [docs/server-layout.md](docs/server-layout.md) | Where every program keeps its data on a server: one ZFS parent dataset each, under `/srv/<app>`, with the same standard datasets; the shared exports; names outside the pool | Locked 22 December 2026 (client folders open) |
| [docs/event-folder.md](docs/event-folder.md) | How programs publish data to each other and accept it back: the `event_folder` | Locked 22 December 2026 |
| [docs/design-principles.md](docs/design-principles.md) | The principles every program follows | Proposed |
| [docs/project-scope-features.md](docs/project-scope-features.md) | Who covers which feature; the designs moved out of Magvault | Moved from `odofad/database` |
| Vitalstatistix `docs/app-health.md` | The health file a program with a running service writes, and Vitalstatistix reads (`app-health/1`) | Locked (stix, 7e05177) |

## Licence

Apache License 2.0 (see [LICENSE](LICENSE)).
