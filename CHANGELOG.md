# Changelog

## 1.0.2 - 2026-11-29

### Fixed

- The capability probe's three-step order check now expects `AMMAG`, which is GAMMA written backwards. The old key `AGMA` failed every model that answered correctly, so a T2 or T3 model was refused at setup.
- `/lvr-init-new-idea` can start again in a folder where an earlier setup stopped before the interview, such as after a failed probe. The Folder Gate returns `pass_restart` instead of calling the folder a damaged project, and the old journal is kept.

## 1.0.1 - 2026-11-27

Fixes for the five defects found in the real-project planning trials.

### Added

- `answer record --source` stores who gave each answer (`owner`, `delegated_agent`, or `accepted_recommendation`). The dashboard counts the sources per Section.
- `decision status` lets an approved decision change status through a journaled `decision_status_changed` event. The dashboard shows the change.
- `review correct` appends a correction to an earlier review ledger line with a reason, so the append-only ledger can be fixed without rewriting it. The dashboard shows the corrected round count.
- `booster check` records where each core booster is read from (`project` or `host`) and each copy's version and folder hash. A copy in the user's home skill folder counts as present.

### Changed

- The interview skills resolve the conversation language again before each question batch and after each recorded answer batch. `answer record` returns `reply_language` as a reminder.

## 1.0.0 - 2026-11-27

### Added

- Seven planning and build skills with portable state, resumable checkpoints, and structured review evidence.
- Ten product profiles with tailored planning files and release checks.
- Project-local specialist routing with read-only native and inline transports.
- A read-only dashboard with plan files, diagrams, progress, sessions, and review history.
- A sample plan and screenshots for the dashboard, legacy generator, and CLI.
- Repository language and skill packaging checks, plus a portable test matrix for Linux, macOS, and Windows.
- Two real-project planning trials with reviewed handoff bundles in `examples/trials-2026-11/`.

### Changed

- Renamed the review skill to `/lvr-review-plan`.
- The interface and generated documents use English. Agent conversation follows the user's language.
- The dashboard opens existing `.lvr` and legacy `.lvp` projects. The older generator remains available through the opt-in legacy route.

### Security

- Mermaid diagrams are sanitized into SVG nodes before insertion into the dashboard.
- Upgraded the affected `minimatch` dependency to `11.0.9` through its upstream consumer.
