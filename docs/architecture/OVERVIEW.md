# Architecture hypotheses

Status: proposed, pending research and spikes. No production code yet.

## Deployment models

Desktop/mobile: autonomous application core, local SQLite and user-controlled filesystem. Self-hosted: optional ASP.NET Core API + PostgreSQL + local/S3 assets. Managed cloud: same protocol and core with multi-tenant isolation, quotas, billing and private object storage. Browser client is optional. No server dependency for basic local use. No hosted audio. Modular monolith first; vertical slices; split processes only for measurable operational/security reasons.

Candidate baseline: .NET 10 LTS, C#, EF Core (provider-specific migrations as needed), SQLite FTS5, PostgreSQL search/trigram, REST/OpenAPI, GitHub Actions, xUnit, Docker Compose. MAUI/Blazor Hybrid vs Avalonia remains open; Linux support, packaging and rendering must be tested. No compulsory GPU or external AI.

## Data and files

Separate Work, Edition, PrintVariant/Design, OwnedCopy or AccessEntitlement, DigitalAsset and AssetVersion, LiterarySeries, PublishingCollection, physical location, reading events, wishes and collection preferences. Avoid treating ISBN as a unique design identifier. Model shared metadata vs private overrides; licensed data only. Local paths are device-specific, not synced verbatim. Immutable original, SHA-256 integrity, staging/atomic promotion, reconciliation of DB and filesystem; managed and referenced modes. No cross-account binary dedup by default.

Stable IDs, versions, change tracking/outbox, tombstones and idempotent operations are candidates. Sync incremental and offline-safe; do not assume entire-record last-write-wins; explicitly handle concurrent edits, deletes, duplicates and schema evolution. Defer protocol choice to S03. Backup is distinct from sync; restore tests required.

## Security and cost boundaries

Untrusted EPUB/PDF: cap expansion, entries, processing time and memory; block traversal, XXE, active scripts and external resource fetches. Isolate converters and rendering. Cloud: per-resource authorisation, private object storage, short-lived signed URLs, quotas, abuse prevention, tenant isolation, least privilege and restore drills. No public file sharing or unsupported zero-knowledge claims. AI opt-in, data-minimised, local/BYOK/managed adapters with separate capabilities for vision and text; no secrets in logs; no automatic sending of content. No spoiler-free guarantee without evidence.

Estimate (not benchmark): 1,000 ebooks at 3 MB x 1.5 versions + 0.2 MB metadata/cover per book = 4.7 GB, excluding photos/backups. Model average 2.5 GB per paying cloud user, 50% retention overhead => 3.75 TB per 1,000 paid users. Free local users incur no hosted-file cost; shared services still have costs. First self-hosted test: 2–4 vCPU, 4–8 GB RAM plus files. Production sizing requires workload measurements. Compare object storage, compute, egress, requests, backup, region, licensing, payments and managed AI in R12. Do not set subscription prices until costs and quotas validated.

## Decision register

| ADR | Topic | Required evidence |
|---|---|---|
| 001 | Modular monolith and boundaries | R01/R02 |
| 002 | UI framework/platforms | R04/S01 |
| 003 | Domain model | R05/S02 |
| 004 | Persistence and migrations | S02 |
| 005 | Offline sync | R03/S03 |
| 006 | Storage and backup | S04 |
| 007 | EPUB processing | R07/S05 |
| 008 | Search | S06 |
| 009 | Security/threat model | R01/S04/S05 |
| 010 | External integrations | R08/R09/R11 |
| 011 | Cloud infrastructure | R12 |
| 012 | Licensing | R06 |
| 013 | Privacy and AI boundary | R06/S23 |
| 014 | Durable background jobs | S04/S07 |
| 015 | Exact edition/design matching | R05/R11/S17 |

Record context, alternatives, evidence, decision, consequences and status in individual ADRs when ready. Decide only what is needed for next release. Revisit when evidence changes.

## Risks

Data loss/silent conflicts (S03), damaged originals (S04/S05), framework/platform mismatch (S01), bibliographic ambiguity (S02), licence/brand restrictions (R06), provider terms/limited Polish data (R08–R11), missing spine images (S17), unmanaged recurring costs (R12), DRM/device restrictions (R10), scope creep (release gates). No private books, credentials or user data in this public repository.
