# Flow Agent

Flow Agent is a host-local, CLI-only, script-driven **AGPL/free-software agent runtime** for repeatable, auditable AI-agent workflows. Why it exists and how it relates to Watershed's Liquid and Meta-Harness: [VISION.md](VISION.md).

## Project status

Nothing is released yet. Open work: [PLAN.md](PLAN.md). Release targets, current capabilities and required verification: [PLATFORMS.md](PLATFORMS.md); compilation alone is not a support claim.

## Repo layout

```
core/         core-script (building-block model/parser) and core-policy
              (Tool invocation validation and policy artifacts)
proto/        proto: event and Executor wire schemas/types
flow-agent/   flow-agent-core (engine/runtime/session), flow-agent-cli
              (human CLI, machine-readable run mode, tail/replay/resume, flow acp), and
              flow-agent-executor (one-shot companion for Flow-owned write protection)
install/      the download installer and its tests
docs/         specs, decisions
```

Crate dependencies and major responsibility paths are mapped in [`docs/architecture.md`](docs/architecture.md).

## Build and run

From the repo root:

```console
cargo build --locked --workspace
cargo nextest run --config 'target."cfg(all())".runner = ["node", "../../scripts/run-isolated-rust-test.mjs"]' --locked --workspace --all-targets
```

### Download installation on Linux or macOS

Download distribution is implemented; publication and final acceptance are still pending. Once a version is published, download its platform-specific `.tar.gz` and `SHA256SUMS` from the official [GitHub Releases page](https://github.com/Open-Equilibrium/flow-agent/releases) in a browser. Stop on any browser HTTPS/certificate warning; do not use mirrors or disable verification. No compiler, Node or Python is needed to install. The [download trust contract](SECURITY.md#m12-tool-execution-trust-boundary) explains what the checksum does and does not prove.

In the download directory, set the exact selected release version and platform (`ubuntu-24.04-x86_64` or `macos-27-aarch64`). Run this verification before extracting or executing anything from the download; any failure stops the sequence:

```sh
set -eu
version=0.0.0 # Replace with the selected published version.
platform=ubuntu-24.04-x86_64 # Or macos-27-aarch64.
archive="flow-agent-$version-$platform.tar.gz"
case "$platform" in
  ubuntu-24.04-x86_64)
    awk -v file="$archive" '$2 == file {print}' SHA256SUMS | sha256sum --check - ;;
  macos-27-aarch64)
    awk -v file="$archive" '$2 == file {print}' SHA256SUMS | shasum -a 256 --check - ;;
  *) exit 1 ;;
esac
unpack=$(mktemp -d)
tar -xzf "$archive" -C "$unpack"
install_bundle="$unpack/${archive%.tar.gz}"
printf '%s\n' "$version" "$platform" | cmp - "$install_bundle/bundle-info"
/bin/sh "$install_bundle/install.sh" --prefix "$HOME/.local/flow-agent"
"$HOME/.local/flow-agent/bin/flow" executor check
```

Use a fresh prefix: the installer never upgrades existing binaries. It rejects incompatible bundle/host targets before installing or executing a program, then checks the Default Executor as the intended unprivileged user. Missing host prerequisites are errors; it does not update a kernel, change system security policy or start a privileged service. See [PLATFORMS.md](PLATFORMS.md) for native prerequisites and verification. Mac quarantine/signing acceptance remains a release gate; do not remove quarantine attributes or disable Gatekeeper to bypass a failure.

Alternatively, omit the Default Executor explicitly and select an administrator-reviewed Custom Executor as the operating-system account that will run Flow:

```sh
/bin/sh "$install_bundle/install.sh" \
  --prefix "$HOME/.local/flow-agent" --no-default-executor
"$HOME/.local/flow-agent/bin/flow" executor configure --path /absolute/path/to/custom-executor
"$HOME/.local/flow-agent/bin/flow" executor check
```

`/bin/sh install/install.sh --help` is the canonical option summary. Custom Executor readiness validates the protocol boundary but is not a compatibility or security certification; see the [Executor protocol](PROTOCOL.md#m12-executor-protocol).

### Developer/test installation on Linux or macOS

From the repository root on a supported native host, build and package the normal release binaries. Select the matching platform from the download instructions above; `target/local-download` must not already exist:

```sh
cargo build --locked --release -p flow-agent-cli -p flow-agent-executor
node scripts/run-python.mjs scripts/package_flow_agent.py \
  --binaries target/release --platform "$platform" --output target/local-download
cd target/local-download
```

Then use the same verification and installation sequence above with the workspace version in `Cargo.toml`. The packager only archives supplied binaries and rejects a mismatched executable architecture; it does not build, sign or publish. Complete any required Mac signing before packaging. CI retains each platform's tested archive and checksum file; these are test artifacts, not authorized public releases.

Set `FLOW_AGENT_HOME` to an unused absolute path before exercising local authoring or runtime state. Workspace layout is illustrated in [`docs/concept/V-Spec_FlowAgent.html`](docs/concept/V-Spec_FlowAgent.html). [`PROTOCOL.md`](PROTOCOL.md) defines Registry authoring; the [registry schema](core/core-script/schemas/registry-block.schema.json) documents its intended field/type shape. Checked-in deterministic examples live under [`flow-agent/fixtures/`](flow-agent/fixtures/) and make no provider, subprocess or isolation claim.

For productive execution, initialize the Global Flow home with `flow init`, configure its provider and model through the V-Spec, inspect authoring grammar with `flow create <tool|instruction|phase|flow> --help`, authenticate through the commands in [PROTOCOL.md](PROTOCOL.md), then run the authored Flow. Engineers configure Tool commands and accepted parameters and trust their complete implementations, helpers and delegation chains. The [security contract](SECURITY.md#m12-tool-execution-trust-boundary) owns the productive boundary.

Two logins exist, `openai-codex` (ChatGPT subscription) and `openai-compatible` (base URL and API key); [PROTOCOL.md](PROTOCOL.md#m11-openai-compatible-endpoint-provider) states what each relies on and which endpoints are listed as supported.

The Global Flow home, its configuration authority and the complete command, storage and Executor contract are in [`PROTOCOL.md`](PROTOCOL.md). Flow-owned write protection is not general filesystem, network or hostile-Tool containment.

## Topic index

Each topic's canonical home; other files link there.

| Topic | Canonical home |
|---|---|
| Why Flow Agent exists; relation to Liquid and Meta-Harness | [VISION.md](VISION.md) |
| Open work | [PLAN.md](PLAN.md) |
| Terms | [GLOSSARY.md](GLOSSARY.md) |
| Product target, surfaces and Flow model | [V-Spec](docs/concept/V-Spec_FlowAgent.html) |
| Executor and Flow-owned write protection | [SECURITY.md](SECURITY.md#flow-agent-security-contract); wire: [PROTOCOL.md](PROTOCOL.md#m12-executor-protocol) |
| Execution architecture | [Executor architecture](docs/concept/flow-agent-executor-architecture.md) |
| Configuration authority | [PROTOCOL.md](PROTOCOL.md#local-run-storage-and-m11-conversation-trees) |
| Events, CLI, `flow acp` and storage protocol | [PROTOCOL.md](PROTOCOL.md) |
| Implementation architecture | [docs/architecture.md](docs/architecture.md) |
| Dependency updates and the monthly dependency audit | [SECURITY.md](SECURITY.md#supply-chain) |
| Platforms and Windows | [PLATFORMS.md](PLATFORMS.md) |
| Testing and CI gates | [TESTING.md](TESTING.md#ci) |
| Performance evidence | [PERFORMANCE.md](PERFORMANCE.md#evidence-convention) |
| Rules for contributors and agents | [AGENTS.md](AGENTS.md), [CONTRIBUTING.md](CONTRIBUTING.md) |
| Open decisions | [docs/decisions/open-decisions.html](docs/decisions/open-decisions.html) |
| Accepted decisions | [docs/adr/ADR-LOG.md](docs/adr/ADR-LOG.md) |
| License | [License](#license) |

## License

Flow Agent's files are free software, licensed under the GNU Affero General Public License, version 3 (SPDX-License-Identifier: `AGPL-3.0-only`) unless otherwise stated. The full license text is in [LICENSE](LICENSE). Third-party material retains its own license and is listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Contributions follow [CONTRIBUTING.md](CONTRIBUTING.md).

Copyright (C) 2026 Open-Equilibrium.
