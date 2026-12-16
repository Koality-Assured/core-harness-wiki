---
title: Workstation Onboarding and Prerequisite Verification
slug: supporting/workstation-onboarding
section: supporting
subsection: Setup
severity: high
owner: core-harness-team
updated: 2026-12-16
reviewed: 2026-12-16
summary: >-
  Required and optional workstation prerequisites, isolated Headroom installation via uv, Unified Harness CLI entry points, platform gotchas, and preflight verification gates for Core Harness repositories.
tags:
  - supporting
  - onboarding
  - preflight
  - setup
  - uv
  - headroom
  - qmd
  - ast-grep
related:
  - supporting/qmd-markdown-discovery-pattern
  - supporting/ast-grep-symbol-exploration-pattern
  - supporting/headroom-token-compression-guide
  - supporting/worktree-isolation-cli-tooling
  - supporting/cost-layer-validation-pipeline
  - standards/verification-gates-and-execution-tiers
---

# Workstation Onboarding and Prerequisite Verification

This guide defines the toolchain prerequisites, isolated installation steps, platform-specific failure modes, and automated preflight verification gates required on a workstation running Core Harness repositories.

> [!NOTE]
> Tool-specific operational recipes live under `supporting/` (including [QMD Markdown Discovery Pattern](supporting/qmd-markdown-discovery-pattern), [ast-grep Symbol Exploration Pattern](supporting/ast-grep-symbol-exploration-pattern), and [Headroom Token Compression Guide](supporting/headroom-token-compression-guide)).

---

## Expected Tools & Prerequisites

Use the **Need** column to separate repository-wide baseline prerequisites (`required`) from workflow-specific extensions (`optional`).

### Required Baseline Toolchain

| Tool | Need | Minimum Version | Purpose | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **CPython** | `required` | `3.11+` (`3.13` recommended) | Repository automation & CLI | Must be a real CPython interpreter, never the Windows Store alias stub. |
| **PyYAML** | `required` | `6.0+` | Frontmatter & routing validators | Listed in `requirements-ci.txt` in full router repositories (`pip install pyyaml`). |
| **pytest** | `required` | `9.0+` | Unit & regression test suites | Listed in `requirements-ci.txt` in full router repositories (`pip install pytest`). |
| **requests** | `required` | `2.32+` | CI & HTTP integration helpers | Listed in `requirements-ci.txt` in full router repositories (`pip install requests`). |
| **Node.js** | `required` | `20+` | `@tobilu/qmd`, `npx`, Core Harness Wiki scripts | Ships with `npm` and `npx`. |
| **qmd** | `required` | Current `@tobilu/qmd` | Local Markdown indexing & search | See [QMD Markdown Discovery Pattern](supporting/qmd-markdown-discovery-pattern). |
| **Git** | `required` | `2.40+` | Worktrees & branch isolation | Standard vendor installation. |
| **ast-grep** | `required` | `0.40+` | Structural AST exploration | See [ast-grep Symbol Exploration Pattern](supporting/ast-grep-symbol-exploration-pattern). |
| **uv** | `required` | `0.4+` | Isolated Python tool environments | Used to install and isolate Headroom; see setup below. |
| **Headroom** | `required` | `0.35+` | Output compression (`headroom-ai[proxy,mcp]`) | See [Headroom Token Compression Guide](supporting/headroom-token-compression-guide). |

In full router repositories (when `requirements-ci.txt` is present at the repository root), install shared Python CI dependencies together using:

```bash
python -m pip install -r requirements-ci.txt
```

### Optional Workflow Extensions

| Tool | Scope | Minimum Version | Purpose | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Unified Harness CLI (`harness`)** | `cli` | Current | Control plane (`preflight`, `local onboarding`, `status`, `chat`) | In full router repositories, root wrappers (`harness.cmd`, `harness.ps1`, `harness.sh`) fall back to `python scripts/cli/harness.py`. |
| **cryptography** | `vault` | `44.0+` | Encrypted local secret vault fallback | Listed in `requirements-ci.txt` in full router repositories; falls back to OS keyring when absent. |
| **rich**, `prompt_toolkit` | `cli-tui` | Current | Interactive `harness chat` TUI & completion | Falls back to plain text when absent. |
| **Web distillation stack** (`trafilatura`, `readability-lxml`, `markdownify`, `httpx`) | `research` | Current | Local HTML distillation & prompt-injection defense | Add `httpx[http2]` when HTTP/2 is required. |
| **GitHub CLI (`gh`)** | `github` | Current | Auth, PR creation, & PR merge checks | Used by [Worktree Isolation CLI Tooling](supporting/worktree-isolation-cli-tooling). |
| **markdownlint-cli2** (`npx`) | `docs` | `0.23+` | Markdown style validation | Invoked via `npx` against `.markdownlint-cli2.jsonc`. |
| **Media & CDP capture** (Chrome/Edge + `ffmpeg`) | `media-capture` | Current | Headless browser, terminal, & desktop capture | Probes `CHROME_BIN` / `EDGE_BIN` or standard browser paths plus `ffmpeg`. |
| **Cloudflare (`cf`, `wrangler`)** | `cloudflare` | `cf` current / `wrangler` `4.0+` | DNS, Workers, Pages, & Storage deploy | Install globally via `npm` or run via `npx wrangler`. |
| **Cloud Provider CLIs** (`aws`, `gcloud`, `az`) | `cloud-admin` | `aws 2.15+`, `gcloud` current, `az 2.50+` | Cloud SSO, ADC, & Entra administration | Authenticate via ephemeral SSO/ADC rather than static keys. |
| **IaC & Policy** (`terraform` / `tofu`, `kyverno`) | `iac` / `k8s-policy` | Current | Plans, state workflows, & admission policy tests | Offline policy evaluation before cluster apply. |
| **Mermaid CLI (`mmdc`)** | `diagrams` | `10+` | Offline Mermaid diagram rendering | Optional local renderer; Excalidraw uses the hosted editor with no local npm dependency. |
| **Docker / Noir** | `security-scan` | Current | Attack-surface inventory | Always invoke through the repository wrapper script. |
| **Local AI runtime** (`ollama` / `llama-server`) | `local-ai` | Current | Local model serving & mechanical deferral | Explicit human approval required before download/install. |
| **Maxim Bifrost (`bifrost`)** | `ai-gateway` | `2.3+` | Local AI gateway & fallback routing | Runs on `127.0.0.1:8080` via native binary or Docker Compose. |

---

## Installing `uv` and Headroom

Install `uv` using Astral's official standalone installer, then install Headroom inside an isolated `uv` tool environment:

```powershell
# Windows PowerShell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

```sh
# macOS or Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Open a fresh terminal after installing `uv`, then install Headroom with only the `proxy` and `mcp` extras:

```powershell
uv tool install --python 3.13 "headroom-ai[proxy,mcp]"
uv tool update-shell  # ensures the tool bin directory is on PATH
```

> [!IMPORTANT]
> Do **not** install `headroom-ai[all]`. The `[all]` extra pulls in heavy local PyTorch/ML dependencies that are not required for token compression or MCP proxying.

### Windows `uv` CPython Minor-Link Fallback

If `uv` on Windows downloads CPython 3.13 but reports `Missing expected target directory for Python minor version link`, point `uv tool install` directly at the downloaded versioned interpreter:

```powershell
$uvExe = Join-Path $env:USERPROFILE '.local\bin\uv.exe'
$pythonDir = & $uvExe python dir
$python313Dir = Get-ChildItem -Path $pythonDir -Directory -Filter 'cpython-3.13.*-windows-x86_64-none' |
    Sort-Object Name -Descending | Select-Object -First 1
$python313 = Join-Path $python313Dir.FullName 'python.exe'
& $uvExe tool install --python $python313 "headroom-ai[proxy,mcp]"
```

On Windows, `uv`-managed tools typically land under `%USERPROFILE%\.local\bin`. Confirm that directory is on `PATH` and restart your shell if a command is not recognized.

Verify the installation without starting a background proxy:

```bash
uv --version
headroom --version
headroom --help
```

The Headroom proxy stays stopped until a workflow explicitly starts it on `127.0.0.1`. Headroom remains a required workstation prerequisite even when a restricted environment falls back to `scripts/_lib/tool_output.py`.

---

## Unified Harness CLI

Core Harness repositories ship cross-platform root wrappers (`harness.cmd`, `harness.ps1`, and `harness.sh`) that delegate to a `harness` binary on `PATH` if present, or fall back to `python scripts/cli/harness.py`.

Common entry points:

```bash
python scripts/cli/harness.py preflight --include-optional
python scripts/cli/harness.py local onboarding --profile-only
python scripts/cli/harness.py status
```

---

## Agent Host Compatibility

Install any supported AI coding assistant or CLI host from its official vendor. Repository `AGENTS.md` directives, skills, and Python scripts are host-agnostic:

- Canonical agent definitions live under `ai-tooling/agents/<id>/AGENT.md` alongside A2A capability cards.
- Host-specific adapter stubs act only as thin pointers into canonical repository rules.
- Branching, worktree isolation, and PR workflows follow [Worktree Isolation CLI Tooling](supporting/worktree-isolation-cli-tooling) and [Verification Gates & Execution Tiers](standards/verification-gates-and-execution-tiers).

---

## Common Workstation Gotchas

These platform issues fail silently or break scripts if omitted during onboarding:

| Gotcha | Constraint & Remediation |
| :--- | :--- |
| **Windows Store `python` stub** | `python` may launch Microsoft Store instead of an interpreter. Disable App Execution Aliases for `python.exe` and `python3.exe`, and install CPython 3.11+ from python.org. |
| **PATH ordering** | Place your CPython directory and its `Scripts\` folder ahead of `%LOCALAPPDATA%\Microsoft\WindowsApps` on `PATH`. `pip`-installed `ast-grep` binaries land in `Scripts\`. |
| **Windows console UTF-8** | Legacy Windows PowerShell encoding can corrupt non-ASCII CLI output. Configure UTF-8 console encoding or set `PYTHONIOENCODING=utf-8` when running subprocess pipelines. |
| **QMD PowerShell execution policy** | Windows PowerShell defaults to `Restricted`, blocking npm-installed `qmd.ps1` with `PSSecurityException`. Allow signed/local scripts via `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned -Force`, or invoke `qmd.cmd` / `node`. |
| **QMD index permissions vs missing index** | Always run QMD preflight before setup. A present-but-inaccessible index indicates a sandbox or permissions boundary, not a reason to delete or rebuild the index. |
| **Headroom bind address & extras** | Bind strictly to `127.0.0.1`; never pass `--host 0.0.0.0`. Install `headroom-ai[proxy,mcp]`, never `[all]`. |
| **Cloud & LLM credentials** | Never commit or store static API keys in configuration files. Use AWS SSO (`aws configure sso`), GCP ADC (`gcloud auth application-default login`), Azure Entra (`az login`), and OS keyring / ephemeral environment variables. |
| **Security scanner wrappers** | In full router repositories (when present), invoke repository wrapper scripts (such as `python scripts/results/run_noir_scan.py`) rather than raw `noir` with ad-hoc `--ai-provider` or `--ai-model` flags. |
| **User operational memory** | Store per-user recovery notes under `ai-tooling/memory/user/<git-identity>/` using a stable lowercase handle or identifier. |
| **Windows Smart App Control (SAC)** | Unsigned binaries may be blocked at launch. Run a read-only Code Integrity / SAC preflight before assuming a PATH failure; never disable SAC—recover with a signed vendor build or host-bundled runtime. |
| **IDE ignore files vs worktrees** | Do not list `scratch/worktrees/` in `.cursorignore` (which blocks agent file tools inside active worktrees). Use `.gitignore` and indexing-only ignore files so worktrees stay excluded from embeddings while remaining writable. |
| **Windows shell sandbox limits** | When a host shell sandbox only provides a network proxy without filesystem enforcement, worktree isolation commands require explicit host command approval rather than bypassing worktrees. |

---

## Optional Local AI Runtime & Gateway

Local inference enables zero-cloud-cost execution, offline resilience, and mechanical task deferral (lint fixes, test boilerplate, AST transforms) to local models.

> [!IMPORTANT]
> **Human Approval Gate**: Local AI runtimes and model weights are **optional** and **must not** be downloaded or installed automatically without explicit human approval on the target workstation. Weights consume multiple gigabytes of disk and system/GPU memory.

### Hardware Capability Probe & Activation

Inspect host CPU architecture, system RAM, and GPU VRAM without modifying system state:

```bash
python scripts/cli/harness.py local onboarding --profile-only
```

The probe classifies the machine into a **Hardware Profile Tier** (`Tier A` through `Tier E`) with recommended model selections. Proceed with installation only after explicit human confirmation:

```bash
python scripts/cli/harness.py local onboarding --approve
```

### Local AI Gateway (Optional)

When using Maxim Bifrost as a local unified gateway on `127.0.0.1:8080` with automatic provider fallback (in full router repositories that include `supporting/bifrost/`):

- **Native binary**: `npx @maximhq/bifrost install`
- **Gateway lifecycle** (when `supporting/bifrost/bifrost_manager.py` is present): `python supporting/bifrost/bifrost_manager.py {status|health|validate-config|start|stop}`
- **Containerized setup** (when `supporting/bifrost/docker-compose.yml` is present): `docker compose -f supporting/bifrost/docker-compose.yml up -d`
- **Secret auto-discovery**: Interactive `harness chat` sessions probe host environment variables, `.env` files up to `.git` root, and masked terminal prompts, persisting credentials to the OS keyring or encrypted vault.

---

## Preflight & Verification Gates

Run the automated workstation preflight directly or through the Unified Harness CLI:

```bash
python scripts/onboarding/verify_workstation.py --include-optional
python scripts/cli/harness.py preflight --include-optional
```

Supported flags:

| Flag | Behavior |
| :--- | :--- |
| `--json` | Emit machine-readable JSON diagnostics. |
| `--strict` | Exit non-zero on warnings as well as errors. |
| `--fix` | Print copy-paste remediation commands for missing tools. |
| `--include-optional` | Probe optional workflow extensions and cloud integrations. |

### QMD Index Preflight & Refresh

Before configuring QMD collections, inspect existing hooks and index health:

```bash
python scripts/qmd/qmd_preflight.py --inspect-hooks
```

Reuse a healthy existing index whenever present. Only when preflight reports a missing index and a human explicitly approves mutation, initialize collections:

```bash
python scripts/qmd/setup_qmd_collections.py --apply --approved-by-user --create-missing
```

Add `--embed` only when vector embedding generation is also approved. After landing documentation changes on `main`, refresh the index with:

```bash
python scripts/qmd/refresh_qmd_index.py --approved-by-user
```

### Repository & Wiki Validators

Run the repository-wide structural, cost-layer, and documentation gates as needed:

```bash
python scripts/docs/validate_router_structure.py
python scripts/cost-layers/validate_cost_layers.py
python scripts/docs/run_markdownlint.py
```

For changes inside **Core Harness Wiki** (`core-harness-wiki`), verify content, manifest sync, and automated invariants with zero errors or warnings:

```bash
node docs/scripts/validate-content.mjs
node docs/scripts/build-manifest.mjs
node docs/scripts/sync-site-content.mjs
node docs/scripts/invariants.test.mjs
```

---

## Related Documentation

- [QMD Markdown Discovery Pattern](supporting/qmd-markdown-discovery-pattern)
- [ast-grep Symbol Exploration Pattern](supporting/ast-grep-symbol-exploration-pattern)
- [Headroom Token Compression Guide](supporting/headroom-token-compression-guide)
- [Worktree Isolation CLI Tooling Guide](supporting/worktree-isolation-cli-tooling)
- [Cost Layer Validation Pipeline & Token Metrics](supporting/cost-layer-validation-pipeline)
- [Verification Gates & Execution Tiers Standard](standards/verification-gates-and-execution-tiers)
