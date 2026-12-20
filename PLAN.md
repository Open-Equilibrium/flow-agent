# Plan

Open work, with deliverables and a Definition of Done (DoD). Performance architecture and evidence are canonical in `PERFORMANCE.md`.

## Boundary

Flow Agent is a CLI-only harness. It runs inside normal Git projects but does not own project history, auto-commit, branch management or any project-code VCS engine ([SECURITY.md](SECURITY.md#no-project-vcs)).

## Follow-ups

- The `serde-saphyr` trial against the hostile corpus, before the first release (ADR-0318).
- Before the first release: third-party notices in every bundle for the linked Rust crates and AWS-LC.
- A subflow that waits for its name hangs once its parent has exited.
- On macOS the Executor starts by path after its identity was checked.

## Milestones

### M1.2 — Flow-owned write protection

**Open:** verify the accepted boundary natively, prove the prebuilt installation contract and complete [repository review and closeout](AGENTS.md#session-workflow). [TESTING.md](TESTING.md#native-verification-status) owns native and downloaded-bundle acceptance results, [PERFORMANCE.md](PERFORMANCE.md#flow-agent) native measurements, [SECURITY.md](SECURITY.md#flow-agent-security-contract) the security and installation decisions and [PROTOCOL.md](PROTOCOL.md#m12-executor-protocol) the wire contract. Configuration administration stays manual for the first release; deferred work is in the [later roadmap](#later-roadmap). Standard Tools ([D-066](docs/decisions/open-decisions.html#d-066)) and release publication safeguards ([D-065](docs/decisions/open-decisions.html#d-065)) are decided before the first release.

**DoD:** Verify the accepted boundary on both native targets in [PLATFORMS.md](PLATFORMS.md), prove the prebuilt installation contract, and complete the canonical test, performance and review gates. Cross-compilation, historical isolation tests and mechanism experiments do not prove the replacement. Meta-Harness, T3 Code and Liquid never acquire ownership of Flow's Executor or Tool protection.

## Later roadmap

These entries retain scope and decision context, not detailed future-feature specifications or release commitments.

### Deferred features

Later milestones may add typed projections or mappings between Flow, Phase, Instruction, subflow, Tool and addressable artifact inputs/outputs; backward edges or an expression language; general retry/fallback policies; and automatic Tool imports referenced by Instructions. Dynamic proposals to add a Phase, child Phase or Flow at run time—including one-run versus persisted approval and an operator opt-out—also remain deferred. A durable ordered Conversation-status inventory may replace the query-only CV-03 admission bound when larger inventories are required; it must define transaction, recovery and consistency rules without replacing Conversation authority. Any future routing or proposal surface requires a finite schema, permissions, complete allowed/rejected matrix, provenance, replay and approval decision before enablement. The M1.1 routing boundary is canonical in `PROTOCOL.md`.

### Local inference

Accepted target ([V-Spec](docs/concept/V-Spec_FlowAgent.html#accepted-target)): a provider-neutral local-inference path that runs the complete local core path on a provisioned host with network interfaces disabled. Open decisions: provisioning, model/runtime evidence and resource admission ([D-059](docs/decisions/open-decisions.html#d-059)) and the local inference process trust boundary ([D-061](docs/decisions/open-decisions.html#d-061)).

### Tool-initiated configuration changes

**Deferred until after the first release (ADR-0173).** The purpose is to let Tools request limited configuration changes without direct access to Flow files. Manual administration is sufficient initially and avoids building a proposal protocol and approval UI before the core execution boundary is ready.

**Prior discussion:** The approved direction was Flow-applied, scope-limited proposals with default denial, optional local-owner approval or preconfigured limited permission. The initial scope was model/context-budget settings, not credentials, executable selection or Tool permissions. Review after Tool completion, bounded waiting, exact non-reusable consent and changes affecting future Runs were intended to avoid self-escalation and accidental repeated changes. Revisit the useful scope, unattended operation, review experience and conflict/recovery handling when scheduling this feature; retain no detailed protocol or diagram in advance.

### Protection of other independent Flow installations

**Discussion only; no feature commitment (ADR-0174).** The first release protects this installation's required objects under [SECURITY.md](SECURITY.md#flow-owned-write-protection-and-its-limits). Multiple Runs can share that home. Earlier discussion considered an administrator-listed set of other homes: it could protect deliberately separate installations from each other's Tools, but adds discovery, publication coordination and maintenance complexity. First establish whether users need separate homes instead of shared-home Runs; decide whether to add this protection before specifying it. No automatic whole-disk discovery or future delivery is approved.
