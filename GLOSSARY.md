# Glossary

Canonical terms. Use these exactly; do not introduce synonyms.

## Products and roles

- **Flow Agent** — Host-local, CLI-only, Rust-core, script-driven deterministic Flow runtime (not a generic coding agent). Guarantees: [SECURITY.md](SECURITY.md#flow-agent-security-contract). Open work: [PLAN.md](PLAN.md). CLI binary: `flow`.
- **Meta-Harness** — Watershed's headless, host-scoped control plane over CLI agent harnesses, built on a pinned T3 Code server; it runs Flow Agent as a T3 Code ACP provider via `flow acp`. CLI binary: `meta`. Canonical: [Watershed](https://github.com/Open-Equilibrium/watershed).
- **Liquid** — Watershed's local-first workspace product; it presents the agent threads Meta-Harness serves, Flow Agent's included. CLI binary: `liq`. Canonical: [Watershed](https://github.com/Open-Equilibrium/watershed).
- **T3 Code** — The open-source agent GUI and server whose threads drive agent harnesses; a thread starts Flow Agent through `flow acp` ([PROTOCOL.md](PROTOCOL.md#acp-binding-flow-acp)).
- **Agentic Engineer** — A technically proficient person who configures Flow Agent Building Blocks and their capability limits, and accepts responsibility for the resulting Flow behavior.
- **Operator** — The person or process that invokes Flow Agent and owns its host identity and runtime data. An operator may be an Agentic Engineer or may only run a predefined Flow.
- **Core** — Shared libraries for Building Blocks (`core-script`), invocation-policy validation (`core-policy`) and protocol types (`proto`).
- **Protocol** — Flow Agent's versioned public contract: events, CLI, `flow acp` and the Executor wire. Canonical: [PROTOCOL.md](PROTOCOL.md).
- **Offline after provisioning** — The state in which installed binaries, approved artifacts, required Global Flow configuration, one Runtime binding and local-runtime readiness are present, so the local core paths run with network interfaces disabled. Requested remote-only actions fail visibly when unavailable; they never block local work. Canonical: [VISION.md](VISION.md#local-operation).
- **Runtime binding** — Device-local resolution from a Flow's model/runtime requirements to one concrete provider endpoint and its provider/model identity, with optional local artifact and runtime identity, optional credential reference and resource policy. Credential material stays in its Flow-owned protected store. Operational host state, not Global Flow configuration or Conversation authority; [D-059](docs/decisions/open-decisions.html#d-059) owns the exact schema. Canonical: [VISION.md](VISION.md#local-operation).
- **AGPL/free-software posture** — The project's commitment to transparent, inspectable, self-hostable software under the repository's `AGPL-3.0-only` license; not a proprietary/open-core monetization stance.
- **Topic branch** — Short-lived Git branch for one logical change; can span multiple sessions and is PR'd back to `main`.

## Flow Agent primitives

- **Building Block** — The flexible, modular and recursive unit of configuration; every Tool, Instruction, Phase and Flow is a building block. Flows can contain flows.
- **Global Flow configuration** — Flow Agent configuration and Building Blocks resolved only from `FLOW_AGENT_HOME` (default `.flow` beneath the user home). Project-local configuration layers are never discovered; project-specific behavior is expressed by selecting or authoring a Flow. `AGENTS.md` is an instruction channel without technical configuration authority.
- **Building-block registry** — The resolver for addressable Tools, Instructions, Phases and Flows. In v0 it safely catalogs one-block YAML entries under a configured root, then retains only the selected Flow's transitive definition closure, once per unique definition.
- **Canonical serialization** — Deterministic UTF-8 JSON of the validated, registry-resolved selected definition closure; equivalent closures serialize to the same bytes.
- **Tool** — A Phase-scoped capability with an exact command identity (predefined or own script) and typed accepted parameters. The provider may request it but cannot change its invocation contract; the Engineer trusts its complete implementation and dependency chain.
- **Policy artifact** — The canonical JSON that `core-policy` produces for a Tool's validated command and parameter contract. It is not a filesystem, network or process-containment policy. Fixture evaluation proves deterministic invocation decisions, not OS security.
- **Predefined-command registry** — The trusted id-to-executable map for predefined-command Tools. A script names a `command_id`; Flow Agent resolves it to one executable identity, combined with the script's literal base `argv`, without PATH lookup or shell parsing.
- **Predefined-command Tool** — A Tool that names a fixed command id resolved through the predefined-command registry. Fixtures emulate its result; productive execution sends the verified identity through the Executor.
- **Allowed parameter** — A reviewed parameter spec for a Tool: exact name, typed shape, required flag and constraints (enum, pattern/length, integer range). Unknown or invalid parameters are denied before tool launch.
- **Own-script Tool** — A Tool whose reviewed inline `script_body` uses the fixed v0 `posix-sh` contract. Fixtures interpret only their bounded subset; productive execution uses the same Executor as every other Tool.
- **Instruction** — A modular prompt primitive with typed `{{name}}` parameters. A leaf Phase references Instructions and binds their declared values from its complete typed input; an explicitly selected source filename has no authority or naming semantics.
- **Phase** — The recursive workflow unit. A leaf exposes Instructions and Tools to one provider loop and returns a typed result; a composite runs ordered child Phases and selects one child's result. Either may use a bounded declarative loop.
- **Transition** — An ordered inline forward-sibling rule owned by a Flow or composite Phase. It selects a later sibling only when an exact typed equality predicate matches the successful source result; otherwise execution falls through.
- **Flow** — A fully configured deterministic orchestration of ordered Phases and optional subflows. Whole successful results pass forward by default; a Flow is itself a building block.
- **Subflow** — A Flow a Phase starts ([V-Spec](docs/concept/V-Spec_FlowAgent.html#parallel-subflows)).
- **Subflow instance** — One started Subflow: the Run of its own Conversation, in its own `flow` process, named by subflow id and start order across its root Run's tree, such as `scraper-5`.
- **Task list** — An agent's steps with their status, which T3 Code keeps from an ACP plan and shows as one "Tasks 2/5" row; a Flow's steps are its Phases and Subflow instances ([PROTOCOL.md](PROTOCOL.md#acp-binding-flow-acp)).
- **Flow execution plan** — The finite typed, deterministic and side-effect-free description of resolved Flow invocations, lifecycle boundaries, context inputs and Tool intents consumed by runtime apply.
- **Execution request** — One versioned, bounded request for exactly one validated Tool invocation, bound by a canonical digest. Canonical: [PROTOCOL.md](PROTOCOL.md#m12-executor-protocol).
- **Executor** — A Flow Agent execution component that validates one Execution request, waits for Start, establishes Flow-owned write protection, supervises one Tool invocation and returns a bounded result with enforcement receipt or typed error. Observed cleanup is not a universal hostile-descendant guarantee. Canonical: [PROTOCOL.md](PROTOCOL.md#m12-executor-protocol).
- **Default Executor** — The official `flow-executor` companion, using Linux Bubblewrap/seccomp or macOS Seatbelt to establish Flow-owned write protection before Tool launch. Exact release targets and verification status are in [PLATFORMS.md](PLATFORMS.md).
- **Custom Executor** — An administrator-selected implementation of the same Executor protocol on a supported Flow Agent host. Flow Agent documents the protocol but certifies no third party's compatibility, security or operation.
- **Fixture executor** — The M1 in-process executor enabled only by the canonical fixture profile; it returns deterministic model/Tool doubles and is not a provider, subprocess runner or POSIX shell.
- **Compatibility probe** — A non-authoritative Executor handshake and self-test that can detect known protocol, platform and setup mismatches. Passing it is useful diagnostics, never a compatibility or security guarantee.
- **Enforcement receipt** — The canonical bounded Executor evidence persisted with a terminal Tool attempt: applied backend/platform, active Flow-owned write protection and the request-policy digest. Structural validation does not certify a Custom Executor's truthfulness.
- **Policy emulation** — M1's deterministic in-process evaluation of modeled policy decisions. It proves runtime correctness contracts, not Flow-owned write protection. Canonical: [SECURITY.md](SECURITY.md#m0m1-policy-emulation-scope).
- **Sandbox** — An execution environment whose selected restrictions an operating-system, container or VM mechanism enforces. The term promises neither whole-host containment nor any particular restrictions, so always qualify it: an external sandbox around Flow Agent or the macOS App Sandbox (compared, not selected; ADR-0172). Flow Agent provides no Tool sandbox; its Executor enforces only [Flow-owned write protection](SECURITY.md#flow-agent-security-contract).
- **Sandbox backend** — The operating-system, container or VM mechanism enforcing selected restrictions. Flow's native backends are Linux Bubblewrap/seccomp and macOS Seatbelt; a backend does not understand Building Blocks.
- **Container** — A Sandbox form that isolates processes while sharing the host kernel. The Default Executor uses none, a Custom Executor may, and it is not automatically a sufficient security boundary.
- **Virtual machine (VM)** — An isolated guest system with its own kernel.
- **Flow-owned write protection** — The mandatory native restriction blocking Tools and their newly launched children from writing, deleting, replacing or hardlinking this installation's protected Flow files. It is not general filesystem, process or network containment, and reads are not restricted. Independent unconfined services are outside this boundary. Canonical: [SECURITY.md](SECURITY.md#flow-owned-write-protection-and-its-limits).

## Flow Agent runtime surfaces

- **Access-control list (ACL)** — Operating-system permission entries that grant or deny named users or groups access beyond ordinary file-mode permissions. Installation prerequisites are in [PLATFORMS.md](PLATFORMS.md#installation-prerequisites).
- **flow-value-v0** — The closed, explicitly tagged, provider-neutral M1.1 value contract for root input, Phase and Instruction values, Tool parameters and Tool outputs. Canonical: [PROTOCOL.md](PROTOCOL.md#m11-runtime-values).
- **flow-run-input-v0** — The versioned run-input document holding one complete `flow-value-v0` value for the root Flow. Canonical: [PROTOCOL.md](PROTOCOL.md#m11-runtime-values).
- **flow-tool-result-v0** — The fixed Tool-result envelope for status, stdout and stderr flow values, with exit code only when observed. Canonical: [PROTOCOL.md](PROTOCOL.md#m11-runtime-values).
- **flow-m11-performance-evidence-v0** — Release-mode Ubuntu JSONL schema for the finite M1.1 observational workload set; it records exact inputs, raw samples and unadjusted timing and RSS aggregates without performance thresholds.
- **flow-m12-executor-startup-v0** — Release-mode native-host JSONL schema for the fixed M1.2 one-shot Executor startup observation; canonical workload and evidence policy in [`M1_2_STARTUP_EVIDENCE.md`](flow-agent/benchmarks/M1_2_STARTUP_EVIDENCE.md), without a timing threshold.
- **Conversation** — The complete user-facing work history: one append-only tree of navigable entries and all Runs that belong to it. Continuing from an earlier entry creates a branch. Canonical: [PROTOCOL.md](PROTOCOL.md#local-run-storage-and-m11-conversation-trees).
- **Conversation entry** — One `flow-conversation-entry-v1` history node that links to its parent and to a committed point in one owned linear Run, and binds the terminal recovery snapshot used for compact continuation.
- **Run** — One complete execution of a Flow inside a Conversation, from Flow start to completion or failure; each continuation or branch starts a new Run. Its lowercase, path-safe `run_session_id` is the event `session_id`; replay, Tail and interrupted-Run recovery address it with its `conversation_id`.
- **Steering message** — A chat message delivered to an active Run; the Run takes it after its running provider turn and gives it to the active leaf Phase, without ending the Run. Canonical: [PROTOCOL.md](PROTOCOL.md#acp-binding-flow-acp).
- **Transcript** — The messages and runtime events reachable on a selected conversation branch; the complete tree retains every branch.
- **Durable session history** — The append-only conversation tree plus every owned linear run and referenced immutable source artifact. Provider-context optimization and branch navigation never delete it or roll back external effects.
- **Run Log** — The versioned append-only `run-log.jsonl` of one Run, starting with its definition record; per-Tool Run Logs project only Tool records rather than using separate files. Canonical: [PROTOCOL.md](PROTOCOL.md#local-run-storage-and-m11-conversation-trees).
- **Recovery snapshot** — One bounded, versioned `recovery.jsonl` prefix for a productive Run; it lets the exact Run resume without repeating completed provider or Tool calls. Canonical: [PROTOCOL.md](PROTOCOL.md#local-run-storage-and-m11-conversation-trees).
- **Write-and-sync helper** — The one `fs_guards` boundary every durable Flow Agent file write and sync passes through (ADR-0266). Tests keep a ledger of synced bytes for power-loss simulation, and a source guard refuses writes made outside it.
- **Uncertain attempt** — A durable provider or Tool intent without a committed terminal result. Flow Agent never redispatches it automatically; `PROTOCOL.md` owns reconciliation behavior.
- **Provider reply invalid** — A provider reply that ends but breaks the Responses format. It closes the attempt as `provider_reply_invalid`, is never retried, and differs from both `provider_error` and an uncertain attempt; its contract is in `PROTOCOL.md`.
- **Tool attempt stage** — The `preflight` or `started` stage recorded with a cancelled Tool attempt, stating whether `tool.started` was committed; its contract is in `PROTOCOL.md`.
- **Process cleanup unknown** — The recorded mark that a Tool's processes may outlive its cleanup after the Executor's answer; the attempt keeps that answer and the Run stops with the same reason. Canonical: [SECURITY.md](SECURITY.md#flow-agent-security-contract).
- **Run bundle** — One Run's event/context/recovery segments, Run Log including its definition metadata, and immutable objects.
- **Conversation bundle** — One conversation history plus all owned Run bundles.
- **Host-local session ownership leases** — Exclusive operating-system file leases in the private user-global Workspace store. `PROTOCOL.md` defines their ownership and acquisition contract. Process exit releases leases; none is durable or transferable across hosts.
- **Session marker** — The persistent `session.lock` observability leaf inside a run directory. It is not ownership authority and cannot grant or revoke the lease.
- **Reservation orphan** — An empty run artifact retained and inventoried when rollback cannot prove identity-bound deletion. Its cleanup failure remains visible, and compare-then-unlink never removes it.
- **Event segment** — One append-only canonical JSONL file within a run bundle; rotation bounds individual I/O without starting a new run or resetting sequence/budgets.
- **Resolved flow state** — The current Flow invocation and Phase execution stack, active Instructions and available Tools, typed input/result and runtime state exposed by defined interfaces.
- **OpenAI-compatible endpoint provider** — The `openai-compatible` provider (ADR-0263): one API key kept with its base URL in the protected credential store, speaking the Responses API. Distinct from the subscription login `openai-codex`; [PROTOCOL.md](PROTOCOL.md#m11-openai-compatible-endpoint-provider) owns its contract.
- **Provider context** — The deterministic, bounded projection compiled from resolved flow state and narrowly selected durable history for one model turn; not the full transcript.
- **Context profile** — A versioned deterministic contract for provider-context ordering, budgeting, estimation, projections, hashing and cache boundaries; M1 exposes only `flow-context-v0`. Canonical: [V-Spec](docs/concept/V-Spec_FlowAgent.html#context-compiler).
- **Context manifest** — The reproducible per-provider-turn record of the context profile, budget inputs, ordered included/projected sources, omissions, cache boundaries, token estimate and final context hash.
- **Runtime event** — One normalized event Flow Agent emits over its public contract (see `PROTOCOL.md`); the same events feed JSONL mode, the session store and the [ACP binding](PROTOCOL.md#acp-binding-flow-acp).
- **JSONL event stream** — Flow Agent's headless mode that streams newline-delimited JSON runtime events to stdout for automation/CI/consumers.
- **Session store** — Flow Agent's conversation trees and owned run bundles in a canonical-path-keyed private user-global Workspace store. Runtime state only; **not** a project VCS/history engine.
- **Live-event notification** — A bounded, best-effort wake-up carrying a session's earliest pending and highest committed sequences and no event payload; receivers replay from the authoritative log. Canonical: [PROTOCOL.md](PROTOCOL.md#m1-local-append-and-live-delivery).
- **Persistence-before-notification** — The local guarantee that a session's serial writer appends each event to the authoritative log before updating its high-watermark and notifying; `fsync` is a separate checkpoint. Canonical: [PROTOCOL.md](PROTOCOL.md#m1-local-append-and-live-delivery).
- **Flow registry** — The name/id index used by `flow run <name>` and `flow chat` ([V-Spec](docs/concept/V-Spec_FlowAgent.html#surfaces)).
- **Fixture workspace** — A checked-in test workspace whose explicit canonical fixture profile selects the fixture executor and deterministic stub model.
- **Flow definition ID** — The registry/building-block id of a Flow definition; carried in event payloads as `flow_definition_id`.
- **Runtime flow invocation ID** — The `flow_id` assigned to one root-flow or subflow invocation in a session; distinct from the Flow definition ID and linked to a parent by `parent_flow_id`.
- **Stub model** — A deterministic model double used by tests so golden event streams are byte-stable in CI.
- **Golden flow** — A checked-in flow fixture with a deterministic expected event stream used for capture-and-diff validation.
- **Golden event stream** — A checked-in JSONL event stream with fixed fixture IDs, timestamps, sequence values and canonical event JSONL bytes per `PROTOCOL.md`.
- **Environment allowlist** — A tool-scoped policy-artifact field; its M1 availability and restrictions are defined in [`SECURITY.md`](SECURITY.md).
- **Smoke-flow** — The smallest golden flow: one phase, one tool and one instruction, used as the first localizable gate.
- **Hello-flow** — The showcase golden flow that exercises multiple Phases and scoped Instructions/Tools.
- **Negative fixture** — A tiny flow that intentionally attempts a forbidden operation and must be rejected.
- **HTML render gate** — The CI validation that browser-renders self-contained HTML docs; `pnpm run docs:render-check` invokes `scripts/check-html-render.mjs` at `1440x900` and `390x844`.
