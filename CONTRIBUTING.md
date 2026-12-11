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

## CI/CD cost guardrails

- Prefer pull-request validation and default-branch pushes; avoid running duplicate branch-push and PR pipelines. Cancel superseded PR runs, never an active production deployment.
- Build, test and validate publish output on the runner; keep temporary files local. Do not upload routine binaries, test reports or audit output as Actions artifacts. Use job logs or summaries for diagnostics.
- If a persistent artifact is genuinely required (e.g. distribution or a platform-mandated deployment handoff), document why, limit it to the relevant event and set an explicit short retention period (normally one day). Do not persist user libraries or backups as CI artifacts.
- Preserve deployment approval, test and data-protection gates. Measure private-repository runner usage and storage before introducing additional jobs or recurring schedules. Keep paid overage disabled unless the owner explicitly approves a budget.

Review question: would an ambitious senior engineer still be proud to maintain this change in three years? If not, address the concrete issue or record the trade-off.
