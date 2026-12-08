# Engineering standards

Use English for code, technical documentation and commit messages; user-facing UI supports localisation. Prefer clear, idiomatic C# and cohesive vertical slices; do not add abstraction, packages or projects without a concrete reason. Keep changes small, reviewable and purpose-driven.

- Research and spikes use explicit questions, evidence and exit criteria. Keep disposable code separate; no automatic promotion of proof-of-concept code.
- Record architectural decisions and meaningful trade-offs. Do not silently turn hypotheses into approved decisions.
- Use topic branches and pull requests after repository bootstrap; meaningful commits, focused diffs and tests. No force pushes to shared branches.
- Tests should exercise observable behaviour, particularly import idempotency, data integrity, migration, conflict handling, restore and hostile inputs. Synthetic/licensed fixtures only.
- Run applicable build, formatting, analysis and tests; report what ran and what could not. Never claim validation that did not occur.
- Never commit secrets, private book contents, copyrighted test libraries, or personal data. Verify dependency licences and provenance before adoption.
- Do not overwrite or delete original ebook content as a side effect of import/metadata/repair.
- Prefer accessibility, bounded resource usage, cancellation and safe recovery over premature complexity.

Review question: would an ambitious senior engineer still be proud to maintain this change in three years? If not, address the concrete issue or record the trade-off.
