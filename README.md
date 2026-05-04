# Duo Consensus Harness

Portable Codex + Claude review harness for bounded, auditable dual-agent consensus.

Duo Consensus runs the local Codex CLI and Claude Code CLI as a review-only pair. It captures a task, optional git context, both agents' turns, a synthesized consensus report, and a watchdog audit into local run artifacts.

The goal is not to automate implementation. The goal is to make high-stakes reviews, plans, and commit-readiness checks easier to audit and harder to hand-wave.

## Why This Exists

Single-agent reviews are useful but easy to overtrust. Duo Consensus gives two independent tools the same bounded context, lets them respond to each other once, and forces a final report to classify disagreements instead of hiding them.

The harness is built around a few principles:

- Bounded turns, no infinite debate.
- Review-only behavior, no automatic edits or commits.
- File-backed artifacts for every prompt and response.
- Explicit outcomes: `PASS`, `FAIL`, `USER_DECISION_REQUIRED`, or `INCONCLUSIVE`.
- Watchdog audit for fake agreement, missing evidence, and unsupported claims.
- Local CLI auth only; no API-key Claude mode, MCP, hooks, worktrees, or hidden automation.

## Repository Layout

```text
scripts/
  duo-consensus.sh              # main harness
  test-duo-consensus.sh         # shell test suite with fake providers
agent-policy/
  duo-consensus/v1/protocol.md  # protocol contract
.duo/
  duo-consensus/                # runtime artifacts in consuming repos
templates/
  AGENTS.md                     # Codex-compatible routing policy template
  CLAUDE.md                     # Claude Code routing policy template
  README.md                     # installed operator README template
  project-config.example.env    # optional config template
```

Generated run artifacts are written under `.duo/duo-consensus/runs/` and should not be committed.

## Requirements

- Bash
- Git
- `codex` CLI
- `claude` CLI
- `perl` when provider timeout enforcement is enabled
- `sha256sum` or `shasum`

Run preflight after installation:

```bash
scripts/duo-consensus.sh --preflight-only --repo .
```

Run the test suite:

```bash
scripts/test-duo-consensus.sh
```

## Install Into A Project

Copy this repository's contents into the target project root:

```text
scripts/duo-consensus.sh
scripts/test-duo-consensus.sh
agent-policy/duo-consensus/v1/protocol.md
```

Copy `templates/README.md` to `.duo/duo-consensus/README.md`.

Copy `templates/project-config.example.env` to `.duo/duo-consensus/project-config.example.env`.

Copy `templates/AGENTS.md` and `templates/CLAUDE.md` to the target project root as `AGENTS.md` and `CLAUDE.md`. If the target project already has either file, merge the Duo Consensus sections instead of replacing the whole files.

Add these ignore rules to the target project's `.gitignore`:

```gitignore
# Duo Consensus local run artifacts
.duo/duo-consensus/project-config.env
.duo/duo-consensus/runs/
.duo/duo-consensus/tmp/
```

Do not copy generated `runs/`, `tmp/`, or machine-local `project-config.env`.

## Quick Start

Review a general question:

```bash
scripts/duo-consensus.sh --caller codex --task "Review this implementation plan for correctness and risks."
```

Review uncommitted work:

```bash
scripts/duo-consensus.sh --caller codex --dirty --task "Review current uncommitted work for commit readiness."
```

Review a branch diff:

```bash
scripts/duo-consensus.sh --caller codex --base origin/main --task "Review this branch for blocking issues."
```

Review a branch plus dirty worktree state:

```bash
scripts/duo-consensus.sh --caller codex --base origin/main --include-dirty --task "Review this branch and current worktree."
```

When Claude Code is the outer caller, use `--caller claude`:

```bash
scripts/duo-consensus.sh --caller claude --dirty --task "Review current uncommitted work for commit readiness."
```

## Outputs

Each run writes a directory:

```text
.duo/duo-consensus/runs/<timestamp>-<pid>/
```

Read this file first after the run completes:

```text
final-consensus.md
```

Other useful artifacts:

```text
status.txt       # completed/failed state
metadata.txt     # run config and command metadata
checksums.txt    # artifact checksums
watchdog.md      # watchdog audit, when it runs
prompts/         # prompts sent to providers
turns/           # provider responses
logs/            # stdout/stderr logs
snapshot/        # captured git context
```

## Decisions And Exit Codes

Consensus reports begin with exactly one decision line:

```text
DUO_CONSENSUS_DECISION: PASS
DUO_CONSENSUS_DECISION: FAIL
DUO_CONSENSUS_DECISION: USER_DECISION_REQUIRED
DUO_CONSENSUS_DECISION: INCONCLUSIVE
```

Exit codes:

- `0`: final decision is `PASS` and watchdog passes.
- `1`: final decision is `FAIL` and watchdog passes.
- `2`: final decision is `USER_DECISION_REQUIRED` or unresolved `INCONCLUSIVE` and watchdog passes.
- `3`: malformed consensus or malformed resolution consensus.
- `4`: watchdog failure or malformed watchdog output.
- `5`: harness-imposed provider timeout or required provider output missing/empty.

Provider process failures keep their provider exit code. Timeout and empty-output failures use exit code `5`.

## Configuration

Optional project config:

```text
.duo/duo-consensus/project-config.env
```

Start from:

```text
templates/project-config.example.env
```

Supported keys:

- `DUO_CONFIG`
- `DUO_BASE_BRANCH`
- `DUO_MAX_ROUNDS`
- `DUO_ARTIFACT_ROOT`
- `DUO_MAX_PATCH_BYTES`
- `DUO_PROVIDER_TIMEOUT_SECONDS`
- `DUO_ALLOW_SENSITIVE_UNTRACKED`
- `DUO_CODEX_MODEL`
- `DUO_CLAUDE_MODEL`
- `DUO_WATCHDOG_CALLER`

Do not put secrets in project config.

## Security Model

Duo Consensus treats task text, diffs, prior turns, and reports as untrusted data unless explicitly framed as operator instructions.

The harness enforces:

- Neutral temporary working directories for provider execution.
- Codex read-only sandboxing.
- Claude Code `--permission-mode plan` with no tools.
- No API-key Claude mode.
- No `--bare`.
- No hooks, MCP servers, worktree automation, auto-fixes, or auto-commits.
- Sensitive untracked-file refusal by default.
- Patch-size cap before context is sent to providers.
- Provider timeout and required-output checks.

## Scope

Good use cases:

- Implementation-plan reviews.
- Commit-readiness reviews.
- Design tradeoff reviews.
- Comparing Codex and Claude opinions.
- Auditable review records for complex decisions.

Out of scope:

- Implementation.
- Automatic code modification.
- Pull request automation.
- Long-running multi-agent orchestration.
- Task queues or locks.
- Provider API integrations.

## Limitations

- Live provider quality and latency depend on local Codex and Claude CLI behavior.
- A watchdog failure can mean the generated consensus overclaimed support; inspect `watchdog.md`.
- A timeout can be a provider issue, not a harness bug; inspect `status.txt` and logs.
- The harness is intentionally conservative around suspicious untracked files.
- It is a shell harness, not a general workflow engine.

## Development

Run syntax and behavior checks:

```bash
bash -n scripts/duo-consensus.sh scripts/test-duo-consensus.sh
scripts/test-duo-consensus.sh
scripts/duo-consensus.sh --preflight-only --repo .
```

The fake-provider test suite covers turn order, parser behavior, security boundaries, sensitive untracked files, provider failures, provider timeouts, empty output handling, watchdog behavior, and targeted inconclusive resolution.

## License

MIT
