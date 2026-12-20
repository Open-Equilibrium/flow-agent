# AGENTS.md

## Documentation policy

1. **Minimal** — write the least text that fully conveys the point; no filler.
2. **Clean** — one clear structure per file; prune anything outdated on edit.
3. **Non-overlapping** — exactly one canonical home per topic; **reference, never duplicate**.
4. **Single source of truth** — if information belongs in another file, link to it.
5. **Smallest sufficient read** — structure docs so an agent can answer from the smallest relevant file.
6. **Simplicity** — keep structure, code, and documentation as simple as possible; human understanding and reviewability are the bottleneck.
7. **Topic index** — the topic index in `README.md` names each topic's canonical home; add a row before writing about a new topic.
8. **One name per concept** — define each term once in `GLOSSARY.md` before use; no synonyms, and qualify overloaded words such as "sandbox" or "host".
9. **Status by file** — `SECURITY.md` states implemented guarantees and accepted risks only, `PLAN.md` open work only, the V-Spec the target; run and review history stays in Git, CI and GitHub issues.
10. **Short decisions** — an ADR-LOG entry is at most ~600 characters: decision, why, links; details live in the canonical doc, and no proposal file outlives its decision.
11. **Latest evidence** — an evidence file keeps the latest comparable record per workload, plus the one before a workload change.

These rules apply to every file an agent creates or edits, including this one.

## V-Spec exception

The visual V-Spec under `docs/concept/` optimizes for information quality and implementation clarity over token efficiency. Keep it accurate, navigable and self-contained; do not duplicate canonical policy/spec text when a reference is enough.

## Hard rules (non-negotiable)

1. **English only** — all code, comments, docs and identifiers in English.
2. **Never assume. Ask or record.** If anything is ambiguous or underspecified, stop and ask the maintainer, or record the entry in `docs/decisions/open-decisions.html` (assume the reader is _not_ an expert in that area). The file MUST remain valid, self-contained HTML that renders correctly after every change. Do not fill a gap with a guess.
3. **Never decide for the maintainer.** Architectural, product, naming, dependency, licensing and design choices are the maintainer's to make unless the maintainer has explicitly decided them in the current task. ADRs require prior approval (see [Decision flow](#decision-flow)).
4. **Blocked = stop and report.** In autonomous runs, if an open question blocks progress: stop, do not work around it, and return the exact list of decisions needed including realistic options with pros/cons and recommendation.
5. **No secrets.** Never read, print, or commit credentials, tokens, keys, cookies, or `.env` files. Reference CI secrets by name only.
6. **Tests are sacred.** Write a failing (red) test before new behavior; never weaken, skip, delete, or lower coverage thresholds to make a run pass. Tests must be meaningful, behavior-focused, and proportionate to the behavior under test; implementation-symptom tests do not count.
7. **Durable artifacts over chat.** Record decisions and state in files, not in conversation history. Human review is the final gate.
8. **Concurrency awareness.** Another agent may be active in this repository at any time. Coordinate through Git branches/PRs and the open-decisions flow; never assume exclusive ownership of files or branches; expect and cleanly merge parallel changes.

## Decision flow

Open question → add it to `docs/decisions/open-decisions.html` → maintainer decides → record a terse entry in `docs/adr/ADR-LOG.md`.

- **`docs/decisions/open-decisions.html`** is for the human: plain-language explanation, realistic options with pros/cons, a recommendation, renderable, and limited to live decisions.
- **`docs/adr/ADR-LOG.md`** is for agents: minimal, token-efficient, decided items only. ADR ids continue Watershed's numbering, so citations from before the split stay valid.
- **Hygiene limit:** active ADR entries plus live open-decision entries should stay under 100 total; consolidate before 80. Obvious, superseded or purely operational history belongs in the canonical docs, not in permanent decision lists.

## Conventions

- **Audience and responsibility:** Agentic Engineers configure Building Blocks and their capability boundaries; other users may run predefined Flows without making security decisions. Preserve informed configuration choice and keep execution simple; responsibility follows the configured Building Blocks. This never weakens fail-closed invariants, secret handling, explicit destructive actions or required approvals.
- **Platform scope:** follow `PLATFORMS.md`. Do not preserve native Windows compatibility (ADR-0218).
- **Less is more:** prefer deletion and consolidation over addition; every net-new line must be the smallest evidence-backed way to preserve required behavior without duplicating code, tests, docs or abstractions.
- **Maintainability and modularity:** the human maintainer is the bottleneck. Keep modules cohesive, boundaries narrow and responsibilities explicit; reuse only when it reduces duplication and maintenance cost, and avoid abstractions that add indirection without making change simpler. Treat unusually large files as mandatory audit signals; split them when they contain independent reasons to change, not to satisfy an arbitrary line target.
- **Meaningful tests:** follow the test-economy rules in `TESTING.md`.
- **Performance by design:** treat performance as an architecture and refactor KPI under `PERFORMANCE.md`. Prefer bounded, streaming, incremental and concurrency-safe designs; retain comparable observations, but never introduce or enforce estimated timing, throughput or RSS thresholds. Hard security, correctness, capacity, liveness and durability bounds remain mandatory.
- **Commits/branches:** small, scoped; one logical change per change. `main` is PR-only/protected; work happens on short-lived topic branches cut from `main` and PR'd back to `main` ([CONTRIBUTING.md](CONTRIBUTING.md)).
- **Work partitioning:** one Goal/PR addresses one clear risk boundary; keep mechanical renames separate from behavior changes.
- **Independent runtime audit:** before merging a large runtime PR, run a fresh read-only session with no implementation mandate.
- **Dependency changes:** a PR that adds a dependency or moves a pin runs the check in [SECURITY.md](SECURITY.md#supply-chain) and states its result.
- **Definition of Done:** code + tests and coverage per `TESTING.md` + complete relevant performance evidence per `PERFORMANCE.md` + green CI gates (`rustfmt`/`clippy`/`nextest`, coverage, `cargo audit`/`cargo deny`, `lychee` docs link) + docs updated; no new terminology without a `GLOSSARY.md` entry.
- **Repository agent setup:** `AGENTS.md` is a maintainer-owned agent input, not a Flow Agent surface. It is outside tests, coverage, performance, release promises and the Definition of Done; a change limited to it triggers none of those gates.

## Session workflow

1. Gather context from the topic index in `README.md` and the canonical docs it names.
2. For code changes, write the failing behavior test first, make the smallest green fix, then refactor only while green.
3. Run the repository gate defined by `TESTING.md`, `PERFORMANCE.md` and `.github/workflows/ci.yml`.
4. Complete the five KPI reviews below when the Goal requires a whole-project review.
5. Re-run the repository gate on the PR-ready candidate.
6. Open the PR after the reviews are clean and the repository gate covers the final candidate; then check and fix CI, rerunning the gate after any file change.

### KPI reviews

Use one reviewer per KPI on a shared frozen candidate:

1. **Behavioral Correctness:** functionality, completeness, stability, regressions, error handling and meaningful test coverage.
2. **Security & Integrity:** security, trust boundaries, validation, data integrity, secrets and unsafe reachable states.
3. **Concurrency & Resources:** concurrency, asynchronous/lifecycle correctness, races/deadlocks, cleanup/resource leaks, I/O behavior and materially relevant performance.
4. **Architecture & Simplicity:** simplicity, maintainability, modularity, duplication, dead code, dependency hygiene and human readability.
5. **Contracts & UX:** CLI/protocol contracts, documentation quality and operator usability.

A clean review belongs to its reviewed freeze. After a change, certification carries forward only when a same-tier reviewer examines the diff and its effect paths and evidences that none of its reviewed invariants can be affected; otherwise repeat the relevant full review.

## Closeout open search-space stop

A review role is in an open search space only when all of these are true:

1. Confirmed or plausible findings are semantically equivalent variants of one bug class, such as alternate quoting, wrappers, encodings, bindings, or delayed execution.
2. The current design has no finite, testable completion criterion that would prove the whole class handled.
3. Another review would enumerate examples instead of verifying a general invariant or bounded grammar.

When triggered, the role result is `BLOCKED`, never clean; a green gate does not clear the blocker. Keep completed, validated fixes, remove incomplete experiments, and rerun the touched-area checks. Add or update one entry in `docs/decisions/open-decisions.html` with the affected boundary, why completion is unbounded, known fixed and unresolved examples, realistic options with tradeoffs, a recommendation, the maintainer decision required, and a finite acceptance criterion for resuming. Resume only after that decision is recorded through the decision flow.
