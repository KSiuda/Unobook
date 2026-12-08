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

## Composition first

Prefer composition and delegation over implementation inheritance. Use inheritance only when a genuine substitutable is-a relationship or a framework contract warrants it; explain nontrivial hierarchies in review. Do not prohibit framework-required base types.

- Model bibliographic identity, editions, copies, access entitlements and file versions as collaborating domain concepts with explicit invariants, not a hierarchy of book formats. Do not replace inheritance with an unrestricted bag of nullable components.
- Prefer small cohesive concrete types, value objects and pure functions. Introduce narrow interfaces at meaningful variability or I/O boundaries; avoid interface-per-class and generic base-service/repository hierarchies.
- Compose import stages, repair rules, format handlers, metadata providers, storage adapters and sync policies explicitly. Keep orchestration and domain invariants visible; use decorators or standard infrastructure middleware only where cross-cutting behaviour warrants them.
- Use constructor injection for required dependencies and explicit composition roots for desktop, mobile and server. Avoid service locators and hidden global state. Keep platform-specific code behind well-defined boundaries.
- Default to sealed implementation classes when extension through inheritance is not intended; do not make members virtual merely for mocking. Test observable behaviour and use fakes at real boundaries.
- Prefer cohesive feature slices over giant orchestrators or excessive micro-classes. Composition is a design preference, not a reason to create abstractions prematurely.

Review: can a new format, provider or policy be introduced without modifying unrelated components? Are valid domain combinations enforced? Is the resulting code easier to understand, test and change than the simpler alternative?

Review question: would an ambitious senior engineer still be proud to maintain this change in three years? If not, address the concrete issue or record the trade-off.
