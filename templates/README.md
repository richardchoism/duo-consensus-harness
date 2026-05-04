# Duo Consensus

Duo Consensus runs Codex and Claude as a bounded, review-only pair and writes an auditable report under `.duo/duo-consensus/runs/`.

Use it when you want both agents to review a question, branch diff, or dirty worktree and converge on `PASS`, `FAIL`, `USER_DECISION_REQUIRED`, or `INCONCLUSIVE`.

## Quick Start

```bash
scripts/duo-consensus.sh --caller codex --task "Review this approach for correctness and risks."
```

`--caller` defaults to `codex`. Pass `--caller claude` when Claude Code is the outer caller so the watchdog audit runs on the caller platform.

Review a branch diff:

```bash
scripts/duo-consensus.sh --caller codex --base origin/main --task "Review this branch for blocking issues."
```

Review uncommitted work:

```bash
scripts/duo-consensus.sh --caller codex --dirty --task "Review my staged, unstaged, and untracked work."
```

Review a branch plus uncommitted work:

```bash
scripts/duo-consensus.sh --caller codex --base origin/main --include-dirty --task "Review this branch and current worktree."
```

## Outputs

Each run writes:

```text
.duo/duo-consensus/runs/<timestamp>-<pid>/
```

The stable final report is:

```text
final-consensus.md
```

Other useful artifacts include `metadata.txt`, `checksums.txt`, prompts in `prompts/`, agent turns in `turns/`, and `watchdog.md`.

Run artifacts are local and gitignored. Do not commit `runs/`.

## Decisions

Final reports start with exactly one decision line:

```text
DUO_CONSENSUS_DECISION: PASS
DUO_CONSENSUS_DECISION: FAIL
DUO_CONSENSUS_DECISION: USER_DECISION_REQUIRED
DUO_CONSENSUS_DECISION: INCONCLUSIVE
```

Exit codes:

- `0`: `PASS`
- `1`: `FAIL`
- `2`: `USER_DECISION_REQUIRED` or unresolved `INCONCLUSIVE`
- `3`: malformed consensus or malformed resolution consensus
- `4`: watchdog failure or malformed watchdog output
- `5`: harness-imposed provider timeout or missing/empty required provider output

Provider process failures keep their provider exit code. Harness-imposed timeout and empty-output failures use exit code `5`.

## Arguments

Required:

- `--task TEXT`: question, request, or review goal. Pass as one shell-quoted argument.

Common:

- `--caller codex|claude`: selects which platform performs the watchdog audit. Codex users should pass `codex`; Claude Code users should pass `claude`.
- `--repo PATH`: repository root. Defaults to the current repo.
- `--base REF`: captures `merge-base(HEAD, REF)..HEAD`.
- `--base default`: reads `DUO_BASE_BRANCH` from config.
- `--dirty`: captures staged, unstaged, and untracked regular files.
- `--include-dirty`: with `--base`, appends dirty worktree state.
- `--no-inconclusive-resolution`: skips the one targeted resolution pass after an `INCONCLUSIVE` first consensus.
- `--codex-model MODEL`: Codex model override.
- `--claude-model MODEL`: Claude model override.
- `--artifact-root PATH`: artifact root. Defaults to `.duo/duo-consensus`.
- `--max-patch-bytes N`: refuses to send patches larger than this size.
- `--provider-timeout-seconds N`: timeout per provider call. Defaults to `900`; use `0` to disable.
- `--capture-only`: writes task/context artifacts without calling agents.
- `--preflight-only`: checks required local commands and CLI flags.
- `--help`: prints script help.

Sensitive untracked files:

- `--allow-sensitive-untracked`: allows suspicious untracked names such as `.env`, `*.pem`, `*.key`, private-key names, `credentials*`, `secret*`, or `token*`.
- Do not use this unless the user explicitly confirms that sending those files to both local CLIs is intended.

Invalid combinations:

- Do not combine `--dirty` with `--base`.
- Use `--include-dirty` for branch-plus-worktree review.
- `--dirty` and `--include-dirty` are mutually exclusive.

## Config

Optional project config lives at:

```text
.duo/duo-consensus/project-config.env
```

Start from:

```text
.duo/duo-consensus/project-config.example.env
```

Supported config/environment keys:

- `DUO_CONFIG` (environment only; path to an alternate config file)
- `DUO_BASE_BRANCH`
- `DUO_MAX_ROUNDS` (must be `2` in v1.1)
- `DUO_ARTIFACT_ROOT`
- `DUO_MAX_PATCH_BYTES`
- `DUO_PROVIDER_TIMEOUT_SECONDS`
- `DUO_ALLOW_SENSITIVE_UNTRACKED`
- `DUO_CODEX_MODEL`
- `DUO_CLAUDE_MODEL`
- `DUO_WATCHDOG_CALLER`

Do not put secrets in project config.

## Protocol

Read the full protocol at:

```text
agent-policy/duo-consensus/v1/protocol.md
```

Key v1.1 rules:

- review-only; no auto-fixes, commits, hooks, MCP, worktrees, or full orchestration
- fixed base loop with `DUO_MAX_ROUNDS=2`
- one targeted inconclusive resolution pass when the first consensus is `INCONCLUSIVE`
- `USER_DECISION_REQUIRED` is a valid top-level final decision and exits `2`
- watchdog audits support, fake agreement, and review-only behavior

## Test Suite

Run the harness tests with:

```bash
scripts/test-duo-consensus.sh
```
