# Working on MagStudio

- Start with `PLAN.md`: what is decided (§2), the stages (§3), the backup manager (§4) and the open points (§5).
- MagStudio's documents are rules for **other** programs. A change to `docs/server-layout.md`, `docs/event-folder.md` or `docs/design-principles.md` can affect Magvault, MagPlay, Vitalstatistix and the Library. Say in the commit which programs it touches. A locked document changes only by the owner's decision.
- Decisions go into `PLAN.md` §2 with their date. Open points are the owner's to decide: ask, don't guess.
- House style is Magvault's (`odofad/magvault`): `docs/coding-rulebook.md`, `docs/commit-rulebook.md`, `docs/testing-guidelines.md`. Plain, short sentences. One logical change per commit.
- When code starts (stage 2, the backup manager), it is Rust, like Magvault, with the same checks before every commit: `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test`.
- Never run `zfs destroy`, `zfs rollback`, `zfs receive -F` or `zpool` commands against a real pool while developing. Test against file-backed test pools only.

## Bug reports and test results

- Bots report bugs as Forgejo issues labelled `bot` + `bug`, never as GitHub issues.
- Each failed test step becomes one Forgejo issue labelled `test-failure`, with the plan step id, commit and host, and a link to the evidence.
- Full test reports, screenshots and logs go to odofad/test-evidence, never into the code repo or the issue.
- Fixes reference the issue (`fixes #N`).
- Work happens on dev2, never directly on dev or main.
