# Vision

## Thesis

AI-agent work should be **repeatable, auditable and bounded by what a person reviewed**. Flow Agent is a host-local, CLI-only, script-driven agent runtime: an Agentic Engineer composes Tools, Instructions and Phases into a Flow once, and anyone may then run it the same way, with every provider turn and Tool call recorded for replay and exact Resume.

*Run repeatable, auditable AI-agent workflows from my CLI.*

Flow Agent is not a generic coding agent. Its trust boundary is in [SECURITY.md](SECURITY.md#flow-agent-security-contract); the [execution architecture](docs/concept/flow-agent-executor-architecture.md) explains configuration authority, manual administration and delegated effects; [PLAN.md](PLAN.md) owns open work.

Flow Agent is AGPL/free software: users can inspect, run, self-host, fork and verify its behavior. This is a public-good and community-trust posture, not an open-core monetization model.

## Standalone first

Flow Agent works on its own. Humans, scripts and CI use its public CLI, JSONL event stream and [`flow acp`](PROTOCOL.md#acp-binding-flow-acp) binding. It has one global configuration authority and no project-local configuration discovery; project-specific behavior is an explicit Flow. Nothing reads its private session store.

```mermaid
flowchart TD
  DIRECT["Humans, scripts and CI"] --> FA
  T3["T3 Code thread (flow acp)"] --> FA
  subgraph FLOW["Flow Agent-owned execution boundary"]
    FA["flow process"] <--> PROVIDER["Provider or local model endpoint"]
    FA --> EXECUTOR["Configured Executor"]
    EXECUTOR --> TOOL["Tool under Flow-owned write protection"]
  end
```

## Relation to Liquid and Meta-Harness

Flow Agent began inside [Watershed](https://github.com/Open-Equilibrium/watershed), which builds two further products: **Meta-Harness**, a headless host-scoped control plane that runs agent harnesses through a pinned T3 Code server, and **Liquid**, a local-first workspace that presents agent threads and lets people and agents co-edit it. Flow Agent is the execution layer that makes agent work repeatable; Meta-Harness makes it durable and observable across hosts; Liquid makes it visible and reversible. Each works without the others.

- **Meta-Harness runs Flow Agent like any other harness.** It registers an installed `flow` as a T3 Code ACP provider, and T3 starts `flow acp` for a thread (ADR-0313). One thread is one Conversation; each chat message steers the active Run. Meta-Harness integrates Flow Agent unchanged and adds no gate of its own; it never selects or manages Flow Agent's Executor or Tool protection.
- **Liquid presents Flow Agent's runs.** Liquid shows the T3 Code thread Meta-Harness serves: Phases and Subflow instances as the thread's task list, agent messages, Tool calls and errors, and Stop and steering through the same chat. It reads only what `flow acp` reports.
- **No shared private state.** Flow Agent never reads or writes Liquid or Meta-Harness storage, and they never read its session store; all integration goes through `flow`, its documented protocol and T3 Code. Moving agent work between devices is T3 Code's thread move, later account sync; Flow Agent defines no archive format of its own (ADR-0364).

## Local operation

Flow Agent's long-term core path is **offline after provisioning**: one device runs Flow Agent, a local model endpoint, the Executor and permitted Tools with network interfaces disabled. Remote providers remain explicit optional capabilities; their absence never masquerades as success. This target is accepted architecture, not current provider parity; the provisioning/local-provider contract remains [D-059](docs/decisions/open-decisions.html#d-059) and the local-runtime trust boundary [D-061](docs/decisions/open-decisions.html#d-061).

A Flow states model/runtime requirements, not host addresses. Each host resolves them through a **Runtime binding** that may differ by device. Endpoint paths, credential references, protected credential material, model/runtime artifacts and resource policy remain device-local and never become Flow or Conversation authority. Optional global and harness-start Workspace `AGENTS.md` files are instructions, not configuration authority.

## Non-goals

- No project-code VCS: Flow Agent runs inside normal Git projects but owns no project history, auto-commit or branch management (ADR-0011).
- No general Tool sandbox: Tools are trusted code; Flow Agent enforces only Flow-owned write protection.
- No native Windows support (ADR-0218).
- No Rust embedding API: the `flow` command and its documented protocol are the only supported interfaces (ADR-0364).
