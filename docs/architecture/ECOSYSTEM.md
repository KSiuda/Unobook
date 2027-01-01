# UnoBook ecosystem — target architecture proposal

**Status:** proposed for review, 2027-01-01. Not an accepted ADR, implemented system, or replacement for the existing 0.0 readiness gate. Complements [architecture hypotheses](OVERVIEW.md), the [research register](../research/PLAN.md), and the [delivery plan](../product/ECOSYSTEM-DELIVERY.md). The existing product vision and roadmap remain authoritative until the owner accepts this proposal and reconciles those documents and issues.

## 1. Product and architectural intent

UnoBook combines a local-first library/ebook manager, reading tracker and analytics, edition collector, book discovery and optional community. The product must be useful to one offline reader, and subsequently to a whole book club, without turning a private library into a public upload service.

Non-negotiables inherited from the project: free offline local library with no account/book-count quota, portable files/data, original bytes retained, private optional sync and hosted storage, no hosted/streamed audiobook files, no unauthorized acquisition or DRM bypass, no public ebook sharing, optional AI. Polish-first with English localization from the outset. Windows first, Android next; other platforms and E-Ink require validation. Everything public is explicitly opted into; no automatic publication of ownership, reading history, quotes, annotations, paths, photos or files. Public metadata and user public content have separate provenance, licenses and lifecycle.

## 2. Deployment architecture

Three capabilities, not three mandatory deployments. A local installation has no dependency on either online capability. A hosted deployment may initially be one API/web host and one background process using PostgreSQL. Separate workers/services only when measurements, security isolation or operations justify them.

```mermaid
flowchart TB
  subgraph Device["Local (Windows; Android later)"]
    UI["Native shell + shared Razor UI"] --> Local["Local application use cases"]
    Local --> DB[("SQLite: private library, reading, jobs")]
    Local --> FS[("User-controlled private ebook files")]
    Local --> Clients["Optional discovery, sync and community clients"]
  end
  subgraph Online["Optional ASP.NET Core deployment"]
    Web["Blazor Web App / API"] --> Identity["Identity and authorization"]
    Web --> Public["Public catalog, discovery, community"]
    Web --> Sync["Private sync and asset authorization"]
    Public --> PG[("PostgreSQL: public schema")]
    Identity --> AC[("PostgreSQL: accounts")]
    Sync --> PR[("PostgreSQL: private schema")]
    Sync --> OBJ[("Private object storage")]
    Public --> Jobs["Bounded jobs and moderation"]
  end
  Clients -. "HTTPS; explicit opt-in" .-> Web
  External["Permitted metadata, OPDS, device and bookseller adapters"] -.-> Local
  External -.-> Jobs
  Discord["OazaBot / other API clients"] -. "Scoped API; explicit linkage" .-> Web
```

- **Local app:** domain and use cases execute in-process. No local HTTP server or account required for basic CRUD/import/reading. SQLite and local storage behind real boundaries; device-specific native services for pickers, secure storage, sharing, etc.
- **Self-hosted private hub:** optional account/household configuration, PostgreSQL, sync/feed, local or S3-compatible private asset store. No dependence on official UnoBook cloud. Public community federation is NOT in scope. User can selectively connect to the official public catalog/community in a separate opt-in.
- **Managed online:** same private sync protocol and domain rules, hosted object store, quotas, subscription/billing, backup/restore and web access; optionally official public catalog and community. Free accounts may participate in approved public features without buying storage. Budgets needed even for free accounts. A community account alone does not enable private library sync.
- Native clients share UI where practical, not database access. Web UI can use server use cases or typed API client; all public API calls require server-side authorization. Browser has no implicit access to a local filesystem/SQLite library.

## 3. Stack and decision points

| Area | Preferred candidate | Gate / consequence |
|---|---|---|
| Shared domain, application, server | C#, .NET 10 LTS baseline, ASP.NET Core, EF Core, current supported patch releases | S02 verifies provider mapping; pin SDK/packages only after compatibility check; review support regularly |
| Native shell | .NET MAUI Blazor Hybrid + Razor Class Library (RCL), Windows first / Android next | S01 decision; test packaging and memory/startup/virtualized catalog, file picker, accessibility, actual devices; Linux not a first-party MAUI target |
| Alternative native shell | Avalonia + shared application contracts | Keep as S01 comparator if desktop Linux or MAUI constraints matter; native UI reuse differs from Razor RCL |
| Web | ASP.NET Core Blazor Web App with shared Razor components where appropriate | SSR for public catalog/profile pages, interactive mode only where needed; no separate React frontend in MVP |
| DB | SQLite (local), PostgreSQL (optional server); EF Core provider-specific mappings/migrations | Test actual providers. Portable types and client-generated IDs; avoid pretending PostgreSQL/SQLite behave identically |
| Search | SQLite FTS5 with tested Polish normalization; PostgreSQL full-text/trigram later | S06 benchmark; no Elasticsearch/vector database at start |
| Assets | User filesystem; private local/S3-compatible server store | S04 crash/backup evidence; streaming; no public asset bucket or binary dedup across accounts |
| API/identity | REST/OpenAPI, versioned DTOs; ASP.NET Core Identity or approved OIDC provider, scoped clients | Decide before first online identity; platform-safe token storage, browser cookies/CSRF as appropriate; no homemade auth protocol |
| Jobs | Bounded local dispatcher, database-backed jobs when durable; hosted worker/job table later | S04/S07; no broker, Redis or Kubernetes required for first releases |
| Engineering | xUnit, provider-real integration tests, GitHub Actions, Docker Compose for server | Local unit/integration CI on Linux; actual native packaging/smoke checks on selected Windows/Android tools |
| UI language | English technical source, PL/EN resource files and localized display/formatting | Both locales in first manual flows; no localized data keys |

MAUI is the preferred hypothesis because Windows + Android and web/Razor reuse match the project's current targets and the owner's .NET/Blazor experience. **Do not choose MAUI 10 simply because .NET 10 is LTS.** Microsoft gives MAUI its own support policy: as checked 2027-01-01, MAUI 10 support ends 2027-05-11 and MAUI 11 ends 2028-05-09; S01 should try a supported MAUI 11 host consuming compatible shared libraries, and compare the operational cost of the separate host/runtime targets. If unsupported or awkward, select a coherent supported baseline (or alternative UI) in ADR-002. Linux and E-Ink are not promises. Do not claim cross-platform performance from documentation or Linux-only tests.

Documentary sources (not experimental evidence, checked 2027-01-01):
- [.NET support policy](https://dotnet.microsoft.com/en-us/platform/support/policy)
- [MAUI support policy](https://dotnet.microsoft.com/en-us/platform/support/policy/maui)
- [MAUI supported platforms](https://learn.microsoft.com/en-us/dotnet/maui/supported-platforms)
- [MAUI Blazor Hybrid + Blazor Web App and shared RCL](https://learn.microsoft.com/en-us/aspnet/core/blazor/hybrid/tutorials/maui-blazor-web-app)
- [Avalonia platform overview](https://docs.avaloniaui.net/docs/welcome)
- [EF Core SQLite provider limitations](https://learn.microsoft.com/en-us/ef/core/providers/sqlite/limitations)

## 4. Modular monolith and ownership of data

Use cohesive feature folders/vertical slices, composition, explicit dependency direction and ownership. Do not make each product area a deployable service or create empty projects for future modules. Cross-module workflows use explicit contracts/transactions, with small domain events only where needed. Ownership does not imply a separate database until warranted.

| Bounded area | Owns | Initial host |
|---|---|---|
| Local Catalog | User works, editions, contributors, tags, series and identifiers; private metadata overrides | Local |
| Library & Collector | Copies, access entitlements, physical locations, purchase data, desired edition/design, loans of physical copies | Local |
| Assets & Import | Asset/version/location, fingerprints, import jobs, metadata proposals, storage/reconciliation | Local |
| Reading | Reading attempts, progress observations, dated sessions, ratings, notes, TBR and goals | Local |
| Insights | Rebuildable queries/projections, local reading/collection statistics and wrapped output | Local |
| Device & Reader | External handoff, OPDS, device-specific locators, optional renderer and annotations | Local; later integration |
| Unified Public Catalog | Canonical public metadata, provenance, submissions, alias/merge history, moderation and provider identifiers | Online; later |
| Accounts & Privacy | Accounts, devices, access, explicit publication consent, privacy settings, moderation entitlements | Online; later |
| Private Sync & Storage | Replication cursors, idempotency, conflicts, private data/asset access, quotas and usage | Hub/cloud; later |
| Community | Profiles, public review/reaction, follow/block, clubs, discussions, spoiler-gated readalong, challenge participation, moderation | Online; later |
| Discovery | Explainable ranking using allowed catalog signals and optional user preference data; personal recommendations remain private | Local first; public later |
| Hunter | Offer adapters, exact-edition matching, alert jobs, price history and affiliate disclosures | Local on-demand first; online alerts later |
| Doctor | File diagnosis, repair proposals and new validated immutable versions | Local |
| Billing/Admin | Managed plan, quotas, usage, retention lifecycle, operational metrics | Managed online only |

Do not give Community direct DB/file access to Library, Reading or Assets. Publishing a review, count or profile activity creates an explicit sanitized public projection; withdrawal removes that projection subject to documented retention behavior. Public APIs cannot enumerate private records, paths, notes, assets, sync data or private reading status. No public links to original files.

### Initial solution layout (after readiness; create as needed)

- src/UnoBook.Core — domain concepts, value objects, invariants, pure calculations organized by feature. No EF/UI/hosting dependency.
- src/UnoBook.Application — feature use cases, validation, DTOs and narrow ports for storage, persistence where needed, import, clock and platform services. References Core.
- src/UnoBook.Infrastructure.Local — SQLite/EF mapping, migrations, queries, file storage, bounded jobs, import adapters. References Core/Application. Use explicit persistence/query implementations where needed; no generic repository/UoW wrappers around EF simply for ceremony.
- src/UnoBook.UI — reusable Razor components, page/state/view models, localized resources, CSS design tokens; talks to application/client interfaces, never DbContext/path globals.
- src/UnoBook.App — thin native composition root (framework selected in S01).
- tests/UnoBook.Core.Tests, tests/UnoBook.Local.IntegrationTests — domain/application and real SQLite/filesystem behavior. Add UI/smoke and server tests as justified.
- Later: src/UnoBook.Server (composition root + server feature slices), src/UnoBook.Infrastructure.Server (PostgreSQL, private object store), src/UnoBook.Contracts (versioned API only once used), optional src/UnoBook.Web or server-hosted UI, server integration/authorization tests. A small project can be split when there is a concrete boundary or build reason.
- Shared RCL and use-case contracts do not mean every feature looks identical on desktop, mobile and browser.

Architecture rule: dependency on UI/ORM/auth/cloud never leaks into Core. Keep real use cases concrete; interfaces at a meaningful IO or variability seam. Do not require MediatR, AutoMapper, generic service hierarchies, event sourcing, microservices or message broker by default. S01/S02 may change the project layout before production.

## 5. Data model: connected, not collapsed

```mermaid
erDiagram
  WORK ||--o{ EXPRESSION : realized_as
  EXPRESSION ||--o{ EDITION_CONTENT : appears_in
  EDITION ||--o{ EDITION_CONTENT : contains
  EDITION ||--o{ PRINT_VARIANT : may_have
  EDITION ||--o{ COPY_OR_ACCESS : represents
  PRINT_VARIANT o|--o{ COPY_OR_ACCESS : identifies
  COPY_OR_ACCESS ||--o{ ASSET : may_reference
  ASSET ||--o{ ASSET_VERSION : versions
  ASSET_VERSION ||--o{ DEVICE_LOCATION : has
  WORK ||--o{ READING_ATTEMPT : records
  READING_ATTEMPT ||--o{ READING_SESSION : includes
  READING_ATTEMPT ||--o{ PROGRESS_EVENT : includes
  WORK ||--o{ TBR_ITEM : targeted_by
  WORK ||--o{ WISH : targeted_by
  WORK ||--o{ CATALOG_LINK : may_map_to
```

Conceptual model only. S02 decides exact schema, cardinalities, nullable behavior and whether Expression is first-class immediately or a lightweight child of Work/EditionContent initially. Do not introduce heavy bibliographic-standard hierarchy solely for completeness.

- **Work**: intellectual work (even if no copy). Contributors with roles; alternative titles/pen names. **Expression** represents language/translation or other content version when distinguished. **Edition** is published package/format, publisher/date/ISBN(s), format and page/duration facts. EditionContent association supports anthologies/multi-work volumes.
- **PrintVariant**: observed print or cover/spine/design variant. ISBN is a match signal, not globally unique proof of a work, edition, exact design or owned copy.
- **Copy or access**: distinct physical copies and access/acquisition records (e.g. purchased ebook, subscription audiobook). Track physical condition, acquisition source/time and price only if the user chooses. Audio metadata/duration/progress, not audio bytes. Copy ownership independent of reading. No-file records supported. Use composition with invariants rather than dozens of nullable fields/subclasses.
- **Asset/Version/DeviceLocation**: logical digital asset, immutable versions (full SHA-256 + length), actual device-local paths and availability. No path used as durable identity or synced verbatim. Reader compatibility hashes are separate from integrity hashes. Multiple acquisition records can refer to the same bytes within the user library.
- **LiterarySeries** and **PublishingCollection**, each ordered/grouped membership and optional user preference for edition/design. A wish for a matching paper edition can coexist with ownership of the ebook.
- **ReadingAttempt**: a single first read/reread/DNF of a work, with status and dates. May reference edition/content/access when known, without requiring ownership. **ReadingSession**: optionally dated interval/pages/minutes; **ProgressEvent** records manual or device observation, source, timestamp, format/locator and attempt. A DNF remains in history; a reread is a new attempt, not a reset. Pages, audiobook time, normalized percent and ebook anchors are different data; no false precision in cross-format mapping. Rating may belong to a work or explicit attempt (S02 specifies semantics); private rating need not be a public review.
- **TBR** (intent to read) vs **Wishlist** (intent to acquire, optionally exact edition) separate from inventory and attempts. User can own a book without wanting to read it, read one without owning it, or want an edition of a work already read.
- **Local vs public identity:** local UUIDs/opaque IDs generated offline. Public canonical IDs separate; optional CatalogLink points to accepted public identity and link state. Public aliases redirect after moderated merge; never rewrite locally meaningful history or silently collapse duplicate physical copies. Downloaded catalog snapshots and private field overrides separate, with provenance and user locks. Local CRUD works with no public IDs. Public contribution is an explicit proposal, not automatic publication of private overrides.
- **Analytics:** calculate from attempts/sessions and acquisition events, not from mutable counters only. Define date/timezone, page source, DNF counting, rereads, missing duration, anthology and edition handling. Preserve imported completion-date precision and unknown dates. Treat unknown as unknown, not zero. Rebuild statistics reproducibly and test same book in two formats, reread, partial/DNF, edited dates, year boundary and duplicate imports. Store prices in integer minor units with currency, never sum mixed currency silently.

## 6. Local files, import, search and restore

Import workflow: enumerate (allowlisted input, handle unavailable/unreadable roots) -> bounded validation/extraction -> full hash -> candidate identity match -> preview/approval when ambiguous -> commit/reconcile -> report. Managed mode stages and checks bytes on the target volume before final promotion; referenced mode never moves/deletes original external files by default. DB/file operations use recoverable journal/state machine, not a fictional atomic transaction spanning DB and filesystem. Abort leaves metadata and originals safe. Store job/item IDs and outcomes if a restart must recover work. Reimport of identical bytes is idempotent on a defined import operation; separate acquisition records only through explicit user intent. No scan treats a disconnected drive as deletion authority.

Hostile EPUB/PDF: expansion, entry and size/time limits, no traversal/symlinks outside root, DTD/XXE/external network denied, block active content; no rendering/importing arbitrary scripts. Extraction produces metadata/cover only initially; repair yields new validated bytes after explicit action and retains original. Sandbox/worker isolation before complex untrusted converters/renderers. Synthetic/licensed corpus only.

Search starts from a measured local projection over normalized title, alternative title, authors, ISBN, tags/status and series. Deterministic sort/pagination, test Polish diacritics (including Ł/ł), fuzzy matching only after evidence. Metadata provider adapters return candidates and field provenance; show uncertainties, cache/redistribute only with rights, retain user locks. A sanctioned import falls back to CSV/manual if an integration is not permitted.

Export/backup: versioned portable manifest + catalog and optionally selected files, checksums; restore to clean DB/temp location, validate schema/path/bytes, only promote after complete validation; no automatic overwrite of a live library. Referenced files may be omitted with explicit manifest state or optionally included; no fake completeness. Backup separate from sync; include migration backup, verify reports and restore exercise. Device-specific paths never copied into other devices as active locations.

## 7. Offline sync and online boundary (S03 validates now, implementation at 0.7)

Private sync is an optional application protocol, not direct PostgreSQL access and not whole-DB file sync. Each private library has stable scope and devices; online account is linked by explicit user action. Adopt only after testing two replicas, independent/same-field edits, duplicate creation, retries, delete/edit, clock skew and migration.

Candidate: transactional outbox with stable operation IDs and entity/base revisions; server authorization per library/resource, idempotent mutation handling and monotonic feed cursor; clients pull changes transactionally, preserve tombstones for a defined offline window, rebaseline stale clients safely. Independent field edits can merge according to explicit field policies; conflicting edits create user-resolvable conflict state and preserve both values (especially notes). No device wall-clock blanket last-write-wins. Read/progress events append idempotently; correction/deletion needs explicit semantic operation. Local library remains usable offline, conflict/queue status visible.

Metadata changes and asset transfer separate: transfer only opted-in files via resumable/verified manifest/hash, private asset access, quota before acceptance, short-lived scoped download URL, no public or cross-account dedup. Device paths don't sync. Offline owner retains originals; remote deletion, account deletion, logout and failed sync cannot erase local library without clear explicit user control. Initial server can be private hub before managed subscriptions.

## 8. Public catalog, community and discovery (independent launch gates)

**Catalog:** public searchable work/edition index only for licensed/authorized metadata. Store provider terms/source/field provenance and attribution; users submit correction/merge proposals with reviewer workflow and audit, alias redirects and reversal path. Missing book supports manual local entry immediately; controlled public submissions later. Separate ratings aggregation and user-generated review text from provider metadata. No copying external databases/cover libraries; use authorized APIs, imports and independently contributed records. Research Polish coverage with a representative, rights-respecting sample before a public launch.

**Community:** explicit private/public profile setting, review publication and withdrawal, follow/block/mute, curated clubs, roles/invites, discussions/reports/rate limits. Built-in moderation queue, spam protection, spoiler labels, staff permissions and account/content deletion/export flow before open signup. No DMs, anonymous global feed, public file sharing or federated network in first pilot. A readalong comment carries an edition-aware release threshold or explicit chapter index; if progress/edition alignment is unknown, withhold rather than reveal. Challenge and review publication uses public catalog IDs, never private files. OazaBot via scoped API/webhook integration and account linkage (revocable, idempotent, consented events). Keep existing bot/cohort independent; no automatic migration or publication of its user data.

**Discovery:** begin local: filter-owned TBR, series continuation, estimated length, selected tags/moods/pace, preferences and already-read/DNF exclusions. Provide reason for suggestion; explicit user feedback. Public catalog filtering and optional recommendation service later; licensed metadata and publication consent for any community signals. Default never requires cloud AI; embeddings/ranking experiments and AI gateway only after adequate datasets, rights, privacy and measurable improvement. Recommendations should work with one reader (cold start), not rely on a large user graph.

## 9. Security, operations and commercialization

Threat model before 0.1: file parser/paths, accidental data loss, library backup, dependency/fixture rights, native packaging/update. Before hub/cloud: per-resource and tenant authorization (negative test matrix), identity/refresh and secret handling, transport, upload/storage quotas, retention/delete and restore drills. Before public signup: abuse/reporting, role checks, moderation, protection of private/public separation; review applicable privacy/data-handling requirements and terms with qualified advice. Encrypt transport, protect credentials using platform facilities, redact logs, no automatic telemetry; do not promise end-to-end/zero-knowledge encryption without a tested design. Record security exceptions and operational ownership.

Structured, minimal local operation logs, explicit diagnostics export; online metrics and alerting with redaction, health endpoints, backups, restore exercises, rate limits, job retry/dead-letter handling. Keep single small deployment until measurements justify change. No paid overage, mandatory AI or unlimited free hosted files. Measure unmetered free public services, catalog search/image rights, moderation, storage/egress/backup, inference and payment fees before pricing. Separate support entitlement/subscription from authorization to private resources. Export/retention/grace policy must be approved before accepting payment. Self-host packaging/licensing and product trademark remain owner decisions; this proposal makes no legal clearance claims.

## 10. Decision register additions (proposed)

Retain ADR-001–015 in the existing overview. Extend scope with the following before each relevant gate, without treating this document as acceptance:

| ADR | Topic and trigger |
|---|---|
| 016 | Private-local vs public catalog identity, matching/aliases and rights (design in S02; full decision before catalog pilot) |
| 017 | Reading attempts, progress/events, rating semantics and analytics counting (S02 and local tracker) |
| 018 | Public/private projection, consent and moderation/security boundaries (before public pilot) |
| 019 | Identity/device linking, self-host/official community attachment and scoped integrations (before first account/sync) |
| 020 | Recommendation evaluation and input/privacy policy (before online recommendation engine) |

Primary open questions: native UI and support baseline, bibliographic identity/cardinality, realistic recovery/sync semantics, permitted Polish metadata and offers, licensing/brand, scope and cost of public moderation. Test outcomes and owner review determine decisions. The work plan deliberately sequences these, rather than designing every future feature now.
