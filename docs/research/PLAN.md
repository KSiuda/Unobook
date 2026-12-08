# Research and technical spike plan

Status: proposed / not executed. Research is evidence gathering; a spike is a disposable experiment answering a specific question. Record source URLs, dates, upstream commit SHA, tool/runtime versions, reproducible steps, observations, limitations and recommendation. Negative results are useful. No copied upstream implementation or third-party assets without licence clearance.

## Research register

| ID | Topic | Expected evidence / output |
|---|---|---|
| R01 | BookOrbit source audit | Pin revision; inspect architecture, migrations, queries, domain, import/dedup, paths, metadata, sync, OPDS, EPUB, auth, tests and relevant issue history; distinguish reusable concepts from incompatible server-first assumptions |
| R02 | Calibre and alternatives | Import formats, OPF, file layout, conversion CLI, integration and licence constraints |
| R03 | Local-first sync | Compare versioning, outbox, cursors, tombstones, conflict strategies, CRDT where justified; failure cases |
| R04 | UI platforms | MAUI/Blazor Hybrid vs Avalonia; support, packaging, camera/files, E-Ink, UI sharing, accessibility, licensing |
| R05 | Bibliographic models | Work/edition/copy, translations, ISBN and print variation, literary vs publisher collections; ambiguous matching |
| R06 | Licensing | Project licensing alternatives, AGPL boundary, dependency/asset licences, distribution and trademark clearance; no final legal opinion |
| R07 | EPUB/PDF/formats | Libraries, EPUBCheck, DRM boundaries, formats, portability and security |
| R08 | Metadata providers | Access, quotas, cache/redistribution terms, provenance, coverage of Polish editions |
| R09 | User imports | Goodreads exports, LC, retailers, BookOrbit and Calibre; sanctioned access and formats |
| R10 | Devices | Kindle, Kobo, KOReader, OPDS, BOOX; actual APIs and limitations |
| R11 | Offers and edition evidence | Official APIs/feeds/affiliates, matching exact variants, spine photographs, rights, price and shipping data |
| R12 | Hosting economics | VPS vs managed, EU regions, object storage/egress/requests/backups, billing and AI limits; scenario cost model |

R01–R06 and R07 core import/licensing findings feed the six critical spikes. R08–R12 can start early for feasibility; defer detail until needed.

## Critical spikes (before 0.1)

| ID | Question and test | Exit evidence |
|---|---|---|
| S01 | MAUI Hybrid vs Avalonia: same 10k synthetic catalogue, offline grid/search, virtualisation, file access; mobile packaging/camera and E-Ink feasibility | Comparison with reproducible startup, RAM, p95 search, scroll observations on named hardware; select UI or state blockers |
| S02 | Model + persistence: work with translations, two print designs/same ISBN, multiple copies, ebook versions, anthology, audio access, independent TBR | SQLite prototype, PostgreSQL compatibility check, migrations and invariant tests; proposed schema and trade-offs |
| S03 | Offline sync: two SQLite replicas, prototype server, concurrent independent/same-field edits, duplicate create, delete/edit, retries, clock skew and reconnect | Tests proving convergence/no silent loss for supported cases, explicit conflicts, cursor/tombstone/idempotency design; unresolved risks |
| S04 | Storage integrity: managed/referenced files, hash, atomic staging, external drive missing, interruption, backup and restore | Original unchanged, no broken references after recovery, checksummed restore; decision on layout and lifecycle |
| S05 | EPUB processing: representative synthetic/licensed EPUB2/3 and malformed files; metadata, cover, TOC, repair feasibility, hostile archives | Comparison of candidate libraries/licences, verified extraction, bounded failures, no text mutation without explicit repair; chosen starting approach |
| S06 | Search/performance: 1k/10k/50k/100k synthetic records, FTS5, diacritics, typo strategy, multi-filter and sort | Reproducible benchmark including cold/warm p95, indexes, query plans, RAM; target 10k search p95 <150ms on named hardware or explain revision |

Targets are hypotheses, not benchmark results. Native-device tests require actual suitable hardware/runners. Stop each spike once the decision is supported or its blocking unknowns are documented; no speculative production framework.

## Later spikes

| ID | Experiment | Before |
|---|---|---|
| S07 | 10k file import, cancellation, crash recovery and bounded concurrency | 0.2 |
| S08 | Translation/work/edition matching precision, false-positive tests | 0.2 |
| S09 | Metadata provider adapters, quotas, field locks | 0.2 |
| S10 | Safe EPUB repairs, text equivalence and validation | 0.3 |
| S11 | EPUBCheck/Calibre packaging, sandbox and licensing | 0.3 |
| S12 | Cross-format progress anchors and uncertain alignment | 0.4 |
| S13 | Mobile ISBN scan and offline Bookshop Mode | 0.5 |
| S14 | OPDS, Kindle and KOReader interoperability | 0.5 |
| S15 | E-Ink rendering and refresh | 0.5 |
| S16 | Shelf OCR/vision on consented or synthetic images | 0.6 |
| S17 | Spine/design matching against ground truth, confidence and missing images | 0.6 |
| S18 | Offer aggregation, permitted feeds, dedup/caching, rate budgets | 0.6 |
| S19 | Large-library sync and resumable file transfer | 0.7 |
| S20 | S3-compatible storage, quotas, deletion and backup | 0.7 |
| S21 | Tenant isolation and abuse testing | 0.8 |
| S22 | Billing and storage usage reconciliation | 0.8 |
| S23 | Optional AI gateway, local/BYOK/managed, capabilities and privacy | Before first AI-dependent feature |
| S24 | Story companion, source-bounded retrieval and spoiler leakage tests | 1.x |
| S25 | Existing EPUB/PDF renderers, sandbox and licences | 1.x |

## Reporting template

Question; timebox; inputs and revision; alternatives; methods; reproducible measurements; results; failure cases; recommendation; residual risks; ADR/backlog impact. Never claim a test passed unless executed.
