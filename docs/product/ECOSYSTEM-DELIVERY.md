# UnoBook ecosystem — delivery and work plan proposal

**Status:** proposed for review, 2027-01-01. Companion to [target architecture](../architecture/ECOSYSTEM.md). No release, accepted ADR or implementation readiness is claimed. This proposes a prioritization adjustment to the existing [vision](VISION.md), [roadmap](../../ROADMAP.md), [research/spike plan](../research/PLAN.md) and [epic #1](https://github.com/KSiuda/Unobook/issues/1). Keep their gates until owner review; no duplicate issues have been created by this proposal.

## 1. Product outcome and prioritization

UnoBook should cover five stages of reading life: discover a book; decide whether/whether not to acquire it; manage the actual library and editions; read and record progress; reflect and discuss. Start with one person's local library and reading tracker, then add public catalog/community without replacing local storage/identity.

A successful first release is not a miniature social network. It supports manually cataloguing physical books, legally held digital items and audio access, tracking what is read/owned/wanted separately, importing ebook metadata safely, searching easily, and exporting/restoring the library. It is useful with no Internet, account, AI or cloud. Move basic reading history, rereads, ratings, goals/counts and analytics ahead of advanced Doctor/Hunter/community.

Prioritize user outcomes:
- **P0:** reliable private local catalog, reading tracking, TBR/wishlist, safe import, search, backup/export, PL/EN and file/data integrity.
- **P1:** repeatable bulk and permitted reading-history imports, richer local insights, series/edition management, basic Collector, device handoff and local discovery.
- **P2:** private synchronization, hub or managed hosting, public catalog pilot, community pilot (clubs/books/readalongs) and interoperable APIs.
- **P3:** advanced collector/edition hunter, advanced repair/readers, public recommendation engine, broader social network, author features, AI companion. Pull individual items earlier only with feasibility and user value evidence. Existing safety requirements for import and original preservation are P0, irrespective of Doctor feature priority.

## 2. Existing work inventory and readiness

As of 2027-01-01: default branch remains research/design, no released software. Issues #1–20 are open; do not recreate them. Two open documentation PRs: [#21 BookOrbit partial audit](https://github.com/KSiuda/Unobook/pull/21) (not full R01 evidence; review and complete remaining scope) and [#22 composition-first engineering guideline](https://github.com/KSiuda/Unobook/pull/22) (review, not assumed accepted). This proposal respects their direction without merging either. English code/docs/commits; PL/EN product; topic branches/PRs; no force push; synthetic/licensed test assets.

### Sprint 0 — finish the minimum research and technical gates

Existing epic #1 and ADR readiness issue #20 remain the checkpoint before production. Run short, focused studies rather than indefinite surveys; disposable spikes do not become production by default. Some tasks can overlap across distinct workstreams, but decisions happen in dependency order. Do not mark anything executed based on documentation alone.

| Block | Existing issues | What to deliver / dependency | Suggested timebox (not commitment) |
|---|---|---|---|
| 0A — product + prior evidence | #2 R01, #3 R02, #7 R06, PRs #21/#22 | Review partial audit and guideline, finish critical risk findings, choose proposed dependency/licence strategy and fixtures, distinguish observed from unrun; flag unresolved legal/brand decisions | 2–3 focused days |
| 0B — identity + local model | #6 R05 → #15 S02 | Minimal Work/Expression/Edition/Copy/Access/Asset + ReadingAttempt, progress, TBR/Wish, public-link design; same ISBN, translations, anthology, multiple copies/no file, DNF/reread; SQLite + PostgreSQL migration/invariant checks | 2–4 focused days |
| 0C — client and search | #5 R04 → #14 S01, #15 → #19 S06 | Validate native UI choice/support baseline with equivalent 10k dataset, offline grid/search, packaging, Windows smoke and real-device limitations; FTS5 benchmarks and Polish normalization | 2–4 focused days plus device availability |
| 0D — storage, formats and sync | #3/#8 R07/#15 → #17 S04, #18 S05; #4 R03/#15 → #16 S03 | Tested staged import/recovery/restore, safe EPUB/PDF parsing, two-replica conflict prototype with no silent loss; actual failure injections and docs | 3–6 focused days, split by question |
| 0E — early external feasibility | #9 R08, #10 R09, #11 R10, #12 R11, #13 R12 | Short feasibility/rights checks for Polish catalog, user exports, devices, offers and hosting/moderation costs; defer full adapters until their release gates, document why | 1–3 focused days to triage |
| 0F — go/no-go | #20 | Review accepted/proposed/deferred ADRs, threat model, critical R01–R07 findings, S01–S06 evidence, cost assumptions, licensing strategy and a buildable slice backlog. List unsolved risks, owners and explicit decision to proceed | 0.5–1 focused day after evidence |

Timeboxes are planning estimates, can overlap, exclude waiting for hardware/approval and must be revised after the first findings. If a must-pass spike fails, fix the hypothesis or propose reducing the initial release's scope; do not silently waive data-integrity/licensing/recovery gates. Native test evidence must come from the target OS/device, not emulated by a Linux CI success. No production code before #20 review under current rules. Disposable prototype code may exist in a clearly isolated spike branch.

Add questions to existing work (rather than new duplicate issues):
- #6/#15: refine local-linked/public canonical IDs, reading attempt vs session/event, unknown dates, editions/anthology and rating/analytics counting.
- #5/#14: compare current supported MAUI host baseline with Avalonia; evaluate shared Razor UI and future web, Windows/Android packaging/API constraints, record actual SDK/support versions and UI portability.
- #4/#16: explicit privacy, owner/device scope and append-only progress observations; deletion/edit and public-publication boundary.
- #7/#9/#10: permitted metadata and public reuse distinct from private user CSV imports; plan provider field rights/provenance, fixture rights, independent implementation.
- #13: add non-paying public catalog search, image hosting/traffic and human moderation to costs; managed cloud pricing remains unapproved.
- #20: consider ADR 016–020 as proposed/deferred; accept only blocking/local decisions with evidence.

### First action after plan review

Start #6 and #15 (bibliographic + reading model) and #5/#14 (UI selection), while reviewing #21/#22. Domain spike should be demonstrable without UI and front-end spike must use the same synthetic catalogue workload. Then #16–19 in dependency order; use #20 as the decision gate. User explicitly reviews framework, licensing strategy, and scope before real production code/real libraries.

## 3. Revised milestones, preserving existing version identifiers

The numbering below preserves ROADMAP and references in the existing research/spike plan. These are outcome gates, not promised dates or a waterfall. A separate community/incubation track may advance once public identity/catalog/safety gates pass: advanced Collector or Doctor features are not required to test that track. A single maintainer should still limit work in progress.

| Gate | Outcome | Must deliver / exit condition |
|---|---|---|
| 0.0 | Evidence-backed start | Existing #1/#20 readiness; explicit acceptance or revised gate with rationale |
| 0.1 | First usable local library + reader tracker | Manual catalog/inventory, TBR/wishlist, basic reading attempts/progress/reread/DNF/rating/goal and counts, EPUB/PDF metadata import, search, portable backup/restore, PL/EN, offline native Windows install. No sign-in or cloud |
| 0.2 | Migration into UnoBook | Repeatable bulk file/folder/CSV, supported Goodreads/Calibre and other allowed imports, reading dates/ratings/TBR mapping, explicit preview/matches/errors, durable jobs, idempotency, provenance; LC/StoryGraph only if sanctioned/export available |
| 0.3 | Safe file health and maintenance | Diagnose malformed/missing/duplicate files, recovery, immutable versions, essential validated repair and Kindle profile when evidence permits; no risky conversion without approval |
| 0.4 | Local StoryGraph-style experience and collection | Date-range charts, pace/format/genre/ratings, rereads, goals/wrapped, tags/mood/length filters, owned TBR and series-continuation recommendations, series vs publishing collections, wanted edition/design, notes, physical loan/return; explain calculations and no invented data |
| 0.5 | Native mobile/devices | Android validated offline, ISBN scan, bookshop mode, OPDS/USB/Send to Kindle (supported boundaries), KOReader integration feasibility; actual device tests |
| 0.6 | Collector/Hunter | Shelf/cover recognition optional, legal offer lookup, exact-variant constraints, confidence and shipping/condition; on-demand lookup first. Advanced offers/AI can be deferred independently |
| 0.7 | Self-hosted private hub and sync | Explicit account/device linkage, metadata sync, revisions/conflicts/tombstones, verified selected file transfer, PostgreSQL and Docker, backups; tested convergence/auth/resource isolation; no public library sharing |
| 0.8 | Optional managed cloud | Web access to authorized private data, private object storage, quotas/payment recovery/retention/export, separate opt-in cloud, monitored backup/restore, pricing cost review |
| 0.9 | Public beta of personal library | Supported platforms, install and update, measured reliability/accessibility/performance/security, onboarding, docs, migration, restore rehearsal and feedback |
| 1.0 | Stable personal ecosystem | Tested data portability and supported-platform lifecycle; owner-approved license/brand and support plan; stable release does not depend on network adoption |
| 1.x | Public community/discovery + advanced reader | Public catalog/moderation, community pilot, discovery, OazaBot and opt-in integrations, native reader/advanced collector/AI per demand; separate product launch gates below |

### Parallel product capability gates after online foundation

These are feature-track gates, not new release numbers or a promise to expose community in a specific numbered release. Initial community pilot may be done alongside 0.8–0.9 if the private-sync API, identity, moderated catalog and privacy separation are proven; advanced Hunter need not block it. Pilot may be initiated without selling cloud storage; fund infrastructure explicitly.

| Track | Gate and scope | Acceptance prerequisites |
|---|---|---|
| C1 — Public catalog | Work/edition search, lawful metadata provenance, proposed corrections, catalog links and moderated merges, basic public title pages | R05/R06/R08, ADR-016/018/019; two distinct local/private records can link to same official ID without exposing files/history; attribution and provider/source rights, correction/reversal test, private negative auth tests |
| C2 — Invite-only community | Explicit profiles, reviews, public shelves/activity from selected data, follow/block, clubs/invited members, report/moderation queue; start one controlled book club | C1; registered user can see/use only allowed public/invited resources; hide/withdraw private projections; role/block/report/spam and account export/delete tests. No DMs/global feed/public downloads |
| C3 — Buddy reads, challenges, OazaBot | Progress-gated reactions, chapter/edition thresholds, discussion/reading challenges/bingo, club voting, revocable scoped integration/webhooks | C2 plus progress permission and spoiler-gating tests incl. unknown edition/progress, webhook replay/idempotency and separate bot/community user consent; no imported community without consent |
| D1 — Personal discovery | Explainable local shortlist from owned/TBR, length, read statuses, tags, series gaps and preferences | 0.4; correct exclusion and explanation, no account/AI needed; incomplete metadata safe |
| D2 — Public discovery | Public catalog filtering and optional private personalization, lawful attributes/moods/pace; explicit feedback, measure cold-start and recommendation quality | C1, ADR-020 and evaluation set; no implicit public reading history and no required embeddings/AI |
| C4 — Public opening / author tools | Open signup only after abuse/operations and moderation gate; optional author/publisher profiles, releases/ARC workflows later | C2/C3/D2 where required; approved operating budget, rules, moderation staffing, abuse tests, legal/data review, privacy settings and measured pilot feedback |

## 4. 0.1 implementation — first four increments

After #20 acceptance, create small PRs by user-visible capability. Each increment runs locally and can be tested without later components. Slice A is the first internal demo, not a released product; real personal files should not become test fixtures; production use after safe data/export/restore gate.

- **A — Manual library (first vertical slice):** local app shell, dependency injection, SQLite migration, create work/edition and physical copy or digital/audio metadata-only access record, search/list/filter, PL/EN and restart persistence. User can enter a title, mark ownership or wish, return after restart. Minimal UI and sample data synthetic; no provider/network.
- **B — Reading tracker + TBR:** record reading attempts with manual progress, start/end/reread/DNF and rating; TBR/wishlist independent of ownership; overview count books/known pages and yearly goal. Make typo/unknown date semantics visible; show basic collection/reading stats in the first useful app.
- **C — Safe import/health:** choose EPUB/PDF file/folder; extract supported metadata/cover; preview ambiguous matches; preserve original, managed/referenced policy, full hash, repeat import/idempotence, invalid file report and safe cancellation/recovery; show missing file without deleting records. PDF metadata-only parsing bounded, no reader/converter.
- **D — Backup/search/accessibility and distribution:** portable manifest, selected asset export and clean restore/checksums; migration recovery; benchmark 10k local catalogue; native install smoke, keyboard accessibility and both locales; hostile fixture regression and offline/user-flow check. No real cloud, AI, social, offers or custom full reader.

Candidate issues below are scoped to avoid duplicate research work. Create actual GitHub issues only on approval of this plan / update of #20; map ID to actual issue then. Estimates relative (S = narrow task, M = several cohesive changes or integration, L = split before implementation); these are sizing hypotheses, not commitments.

| Candidate | Size | Depends on | Acceptance criterion |
|---|---|---|---|
| DEV-01 — solution + PR CI | S | #20 | Pinned supported SDK/dependency versions, actual solution, vertical slice folders, unit + real SQLite integration test CI, no routine artifacts, documentation and architecture references |
| DEV-02 — native shell and UI navigation | M | DEV-01, S01 | Windows installs/runs offline, responsive accessible catalog/reading/settings/nav shells, PL/EN resources, no login/network; Android feasibility only per S01 |
| DEV-03 — model and first migration | M | DEV-01, S02 | Generate local stable IDs; Work/Edition/Copy/Access, no-file item, contributor links, unknown edition; migration/invariant tests on local provider, PG compatibility evidence recorded |
| DEV-04 — manual catalogue and copy editing | M | DEV-02/03 | Create/change/archive records; duplicate physical copies intentionally possible; independent digital/audio metadata; validation and restart persistence, no mandatory ISBN |
| DEV-05 — search/filter/sort | M | DEV-03/04, S06 | Polish normalized search across title/author/ISBN, stable pagination/sort/status filters; 10k p95 target from S06 or justified adjusted target, reproducible benchmark |
| DEV-06 — TBR and wishlist | S | DEV-04 | Track unread owned, unowned wanted-to-read, acquire specific edition of already read work; no coupling from ownership/reading status |
| DEV-07 — reading attempt and progress | M | DEV-04, S02 | Start, update, finish, DNF, reread independent of copies; preserve prior attempts, manual percent/known pages, date precision and import-ready IDs; tests for unknown date/edition and repeated finish |
| DEV-08 — ratings and first insights | M | DEV-06/07 | Private rating and annual goal, counts completed attempts/unique works with labels, rereads/DNF separate, known page totals and date period rules; deterministic test fixtures across year boundary |
| DEV-09 — file storage/journal | M | DEV-03, S04 | Safe managed + referenced path/storage, full byte hash, recoverable operation transitions/unavailable source, originals unchanged; failure-injection test per transition |
| DEV-10 — bounded EPUB/PDF metadata adapters | M | DEV-09, S05 | Parse basic supported fields/cover without executing active content; malformed/hostile input handled by limits/report; synthetic/licensed fixtures, dependency licenses recorded |
| DEV-11 — import preview/commit | M | DEV-04/09/10 | File/folder selection with bounded processing, duplicate hash detection, user confirmation on ambiguous edition, idempotent retry, per-item results, cancellation, no silent writes to source |
| DEV-12 — library health and reconcile | S | DEV-09/11 | Missing/unavailable/unreadable states visible, DB/file cleanup safe and explainable, no auto-delete following partial scan; restart recovery tests |
| DEV-13 — portable export/restore | M | DEV-03/06/07/09 | Versioned manifest and optional bytes, checksums, clean-install restore, unsupported schema/corruption reported, no silent loss incl. unknown metadata and reading history |
| DEV-14 — UX and release smoke | M | DEV-02–13 | Actual Windows packaging + restart/offline tests, core flow keyboard-accessible and PL/EN, destructive actions explicit, dependency/migration/backup/security checklist |
| DEV-15 — 0.1 release gate | S | DEV-14 | Run applicable tests/benchmarks/restore and inspect release candidate; record platform/version limitations and owner acceptance; no real release by automation before approval |

Combine S-sized tasks into one focused PR if cohesive; split M if needed. No placeholder microservice, remote system, identity, shared catalog, AI/vector search or social skeleton is required for 0.1. Stable identity and boundary design make these possible later.

### First four user-facing screens (A/B)

1. Library: grid/list with title, author, format, ownership and reading status displayed separately; filters, empty state and manual add.
2. Book details: work with editions and copies/access; record wish/TBR and reading history without owning a book. Avoid hidden destructive merges.
3. Reading: currently reading + progress, finish/DNF and start reread; date/format/ratings optional.
4. Insights: yearly completed attempts, unique works, known pages/rereads/DNF, yearly goal progress and clear incomplete-data note. Full StoryGraph-like charts later at 0.4.

Relative flow: app shell -> manual record -> local persistence -> library search -> TBR/reading -> basic insights -> safe file import -> backup -> release. Do not polish all screens before verifying first record persists and restores.

## 5. Working process

- Single primary repo and an issue per outcome, with description, non-goals, dependencies, acceptance criteria, test plan and ADR links. Keep existing research IDs stable. Never close #2/other studies solely because a partial report is merged.
- Review this planning PR, existing #21/#22, and owner choices. Then reconcile README/VISION/OVERVIEW/ROADMAP/PLAN to accepted changes; amend #1/#20 dependencies, add only nonduplicating work items. A documentation merge alone is not a pass of #20.
- Execute research in timeboxed topic branches or explicitly disposable spikes; record actual source dates and measurements, negative findings, actual runner/OS and versions. Do not silently promote POCs to production.
- Once #20 approved, create 0.1 issues and begin DEV-01/03. Short PRs with code, tests and docs; one or two active feature slices at a time (avoid premature abstraction; composition first). No force pushes, no surprise production deployment, no paid CI overage.
- Definition of done: criterion met with runnable/tested path; invariants enforced; edge/negative cases covered; migration/backup implications reviewed; privacy/localization/accessibility impact addressed; no proprietary user data or copyrighted test library in repo; CI/relevant native tests and limitations reported; PR reviewed.
- PR validation + main validation, cancel superseded PR runs, build/test in runner; no routine artifacts. Native packaging/device verification on real appropriate runner, not Linux-only claims. Official release assets retention/approval defined separately.
- At each milestone: demo, compare acceptance, update ADR/risk register, explicit go/no-go, revise next two increments only. Use pilot feedback before investing in broad social/discovery features.

## 6. Risk and decisions to review now

| Risk | Mitigation / decision owner gate |
|---|---|
| Scope exploding across Calibre, Goodreads, StoryGraph and LubimyCzytać functionality | Small local releases and separate online track; do not make social a 0.1/1.0 blocker |
| UI shell mismatch/support churn | S01 actual packaging and support lifecycle; preserve UI-independent Core; review Linux priority with owner |
| Bibliographic duplication/ambiguous editions or anthology | S02 invariants, explicit uncertain matches, local/public link separation, undo/merge audit |
| Damaged source books, crash, missing disk or bad restore | S04/S05 and release recovery tests; immutable originals, manifest checksums, staged operations |
| Data loss or disclosure in sync | S03 then production adversarial integration tests; conflicts not last-write-wins; explicit local retention and private/public authorization |
| Polish catalog/offer coverage or terms insufficient | R08/R09/R11 test rights and quality; manual entry and user-provided import fallback; no scraped database copy |
| Limited native Kindle progress | R10 supported device protocols/handoff; communicate limitations; do not depend on unsupported API |
| Hosting/public moderation/AI cost | R12 measured unit economics incl. free accounts; no open signup/payment until approved budget/operations |
| Public community abuse, spoiler leakage or private data exposure | Invite-only pilot; report, block, role checks and abuse budget; edition-aware reveal; opt-in projections, restore/privacy tests |
| Licensing, trademark and dependencies | R06 strategy + qualified review where needed; public repo is not an implicit redistribution license; no copied upstream implementation |

Owner review points:
1. Confirm local-first plus optional public features, free local use and private paid cloud (free public account if viable; no file-sharing).
2. Confirm Windows + Android + browser as initial direction, with native Linux/iOS/E-Ink deferred; S01 chooses framework and actual supported SDK.
3. Confirm shifting basic reading and statistics to 0.1, richer insights to 0.4, and invite-only community pilot after identity/catalog/privacy gates without blocking personal release.
4. Decide licensing/brand strategy after R06 and before distribution; no automatic adoption of dependency/source licensing or cloud pricing.
5. Approve current #20 readiness gate (or an explicit revised scope gate), then start production vertical slice. No date, price or untested compatibility guarantee.
