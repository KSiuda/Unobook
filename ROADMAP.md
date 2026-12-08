# Roadmap

Status: 0.0 Research & Design. Versions are outcome gates, not dates. Scope and ordering may change with evidence. P0/P1 in the catalogue do not imply all such features fit the first release.

| Version | Outcome | Scope |
|---|---|---|
| 0.0 | Evidence-backed implementation plan | Research, six critical spikes, ADRs, threat model, MVP backlog, cost model |
| 0.1 | A useful local Windows library | Offline catalogue, EPUB/PDF import, physical/audio records, TBR/wishlist, search, backup/export, PL/EN |
| 0.2 | Repeatable bulk import | Goodreads, LC subject to access, Calibre, BookOrbit import research; durable jobs, inbox, watch folders, field provenance, dedup and merge/split |
| 0.3 | Safe ebook maintenance | Doctor, validation, versioning, original retention, Kindle profile, library health |
| 0.4 | Reading and collection management | Literary series, publisher collections, desired edition/design, loans, reading sessions, statistics, notes |
| 0.5 | Mobile and devices | Android, ISBN, Bookshop Mode, OPDS, USB, Send to Kindle, KOReader feasibility |
| 0.6 | Collector and Hunter | Shelf recognition, permitted offer sources, edition/upgrade/rare hunters, on-demand price checks |
| 0.7 | Self-hosted and sync | Incremental sync, conflict resolution, PostgreSQL, Docker, file transfer, external storage |
| 0.8 | Optional managed cloud | Private object storage, paid quotas, web, subscriptions, backup/restore, alerts, monitoring |
| 0.9 | Public beta | Platform validation, signed builds, accessibility, security, performance, documentation |
| 1.0 | Stable public release | Supported platforms, tested migration and recovery, onboarding, privacy, licence/brand clearance |
| 1.x | Reading ecosystem | Reader, virtual shelf, vocabulary, spoiler-aware companion, optional AI, OazaBot; prioritise by demand |

Continuous remote monitoring requires a server; 0.6 starts with on-demand/local checks. Basic local catalogue is useful before cloud, AI, reader or price alerts. Validate edition data and permitted offer access early even though implementation is later. Do not defer core security or data portability until beta.

## 0.1 MVP acceptance gates

- Install on supported Windows; start and operate offline without sign-in.
- Create/edit work, edition, physical copy, digital copy and audio access without a file; keep reading and ownership independent.
- Import EPUB/PDF from file/folder; extract supported metadata/covers, report malformed files and never modify source files.
- Repeat import is idempotent for identical files; uncertain edition matches require confirmation.
- Search/filter a representative 10k-record library; confirm performance targets on reference hardware.
- Store and locate managed or referenced assets according to validated storage strategy.
- Maintain TBR and wishlist, including unowned works and desired editions.
- Export portable catalogue and selected assets; restore into clean installation, verify checksums.
- Recover from interrupted imports and detect missing external files without deleting catalogue records.
- PL/EN localisation, keyboard-accessible core flows, tests for hostile inputs, migrations, backup and integrity.
- No production cloud or compulsory AI.

## Gate to 0.1

Critical research and spikes recorded with evidence, accepted ADRs for blocking choices, named owners for residual risks, feasible first vertical slice, test corpus of synthetic/licensed files, approved licensing strategy. Deferred research explicitly listed. No prototype automatically promoted into production.
