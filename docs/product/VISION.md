# Product vision

## Outcome and audience

One personal catalogue for readers, physical-book collectors and owners of digital libraries, independent of vendors and file locations. Initial market: Poland, with English localisation from the outset. Windows first; Android next. macOS, iOS, Linux and E-Ink support are subject to validation.

## Product commitments

Local use remains free, offline, accountless and without mandatory telemetry or a local book-count quota. Paid hosting is optional; no free hosted user-file storage. Never host or stream audiobook files. Users can export, restore and retain their files when leaving a paid plan. AI is optional: local endpoints or bring-your-own-key (BYOK), with managed inference paid and metered separately. No undisclosed external processing of books/photos. Integrations are conditional on permitted APIs, licences and feasibility.

## Feature catalogue

P0 = foundation; P1 = core extension; P2 = later extension; P3 = exploratory. All are planned, not shipped. Version mapping in [roadmap](../../ROADMAP.md).

| Area | P0 / P1 | P2 / P3 |
|---|---|---|
| Library | Work, edition, print variant, owned copy/access, digital asset/version; authors, translators, narrators, publishers, ISBN, languages, tags; physical/digital/audio records even without files; search, filters, list/grid/table; manual entry, multiple copies, collections, smart shelves, bulk edit, anthologies | Multiple libraries, family libraries, custom fields |
| Import | EPUB/PDF, directory and drag/drop, CSV/JSON, cover/metadata extraction, repeat-safe import, preview/report/undo, hash dedup; MOBI/AZW3/FB2 where permitted; inbox, watch folders, templates, managed vs referenced storage, read-only sources, removable drives, missing/moved files, merge/split records, durable tasks | Google Drive, purchase receipts, Woblink/Publio/Helion etc. subject to access; OPF export; StoryGraph/Hardcover |
| Metadata | Manual edits, ISBN lookup, Google Books/Open Library, LubimyCzytać, Goodreads where permitted; field-level provenance, source priorities and locks; translation matching, alternate titles/pseudonyms, missing data reports; fuzzy/diacritic-insensitive search | Provider comparison, batch enrichment, external ratings, full-text search |
| Ebook Doctor | Structural/XHTML/CSS/TOC/link validation, safe repairs, immutable original, version history, text integrity checks, Kindle compatibility profile, diagnostics, batch jobs | Font/image optimisation, OCR/hyphenation/typography detection, conversion via permitted tools, preview, opt-in assisted corrections |
| Collector | Physical locations, ISBN/batch scan, condition, purchase price/date, loans and returns, multiple copies, preferred editions | Shelf/cover recognition, photographs, signed/numbered/limited editions, replacement valuation where supported, virtual shelf and inventory/insurance export |
| Reading/TBR | Independent ownership and reading status; wishlist vs TBR; owned/unowned comparison, reading history/rereads, progress, ratings, notes, quotes, bookmarks, sessions | Goals, streaks, heatmaps, reading forecast, random TBR, recommendations, challenges/bingo, Markdown notebook export |
| Series and editions | Literary series vs publishing collections, ordering, subseries, universe, missing volumes, preferred language/translation/publisher/binding/design; exact edition and print variant matching | Release and translation alerts, visual matching of covers/spines and dimensions, completeness by author/collection |
| Hunter | Search legal offers by ISBN/title; explicit hard constraints vs preferences; exact edition first, price second; alternatives clearly marked | Price history/alerts, availability alerts for rare/used editions, upgrade wishlist, shipping and basket optimisation, budget, affiliate disclosures, verified vs probable visual matches |
| Audio | Metadata, access source, narrator/duration, manual progress, local/external references | Audiobookshelf and commercial providers where supported, optional cross-format alignment using user-controlled files; no hosted audio |
| Devices | Send to Kindle, USB/export, local OPDS, mobile ISBN scan, Bookshop Mode (ownership/TBR offline) | Kobo/KOReader, clippings, E-Ink tuning, progress and annotation sync, remote OPDS |
| Reader | External reader handoff initially | Existing EPUB/PDF renderer, settings, dictionary, annotations, TTS, vocabulary/flashcards, paper-to-digital passage lookup, cross-format handoff, spoiler-aware story companion (exploratory) |
| Analytics | Collection, reading history and basic health reports | Reading Wrapped, spending, collection growth, unread purchases, reading pace and achievements |
| Health | Missing files, invalid EPUB, duplicate records, missing covers/metadata, incomplete series, backup status; restore and trash | Batch remediation and scheduled checks |
| Sync/cloud | Export/restore, stable IDs and sync-compatible records | Incremental sync, conflict handling, selective file downloads, self-hosting, BYO storage, private hosted storage with quotas, web access, backups, subscriptions and administration |
| Ecosystem | Goodreads/Calibre imports; LC import if permitted | BookOrbit, Audiobookshelf, KOReader, StoryGraph, Hardcover, OazaBot, blog exports, documented API/CLI; selective shelf sharing and buddy reading, not a standalone social network |
| Security/UX | Safe file parsing, bounded background jobs, error reports, operation log, accessible localisation, keyboard shortcuts, safe updates | Tenant isolation, scoped API keys, OIDC/SSO, abuse controls, billing, diagnostic export, opt-in telemetry, themes |

## Edition Hunter acceptance intent

A desired work can already be owned digitally yet wanted in a matching print edition. A literary series is not a publisher's collection. Users can group editions into their own design families and choose exact ISBN, edition/printing, publisher, translation, binding, height, spine design, sprayed edges and condition as required or preferred. ISBN alone cannot prove matching artwork. Rank verified compatible offers first, then price including delivery when known; show uncertainty and request confirmation if photos or dimensions are absent. Do not silently substitute cheaper incompatible copies. Use only permitted offer/image sources.

## Non-goals

No DRM circumvention, unauthorised acquisition, public ebook-sharing platform, hosted audio, mandatory server/account/AI, or unlimited hosted storage. No promise of direct Kindle progress API or third-party access before validation. No bespoke rendering engine from scratch. No full social network in initial releases.

## Commercial boundary

Free local library and local backup/export; optional self-hosting (licence and packaging TBD); paid managed cloud for hosted files/metadata and sync, web access and related services. Managed AI metered; BYOK/local integration without inference fees from UnoBook. Storage quota, payment terms, grace/export policy, retention and prices to be decided using measured costs and legal review. Shared metadata cache only where licensed. Free services that incur recurring external costs need explicit budgets or on-device alternatives.
