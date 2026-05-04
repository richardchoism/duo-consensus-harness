# Duo Consensus Protocol v1.1

Harness release: `v1.1`

## Purpose

Duo Consensus turns two separate coding agents into a bounded review pair. It replaces manual copy/paste with an auditable, file-backed loop.

This is harness engineering with a small orchestration layer. The harness controls commands, artifacts, and stop states. The orchestration layer controls who speaks, who reads which output, and how disagreements are classified.

V1.1 adds a bounded targeted resolution phase for inconclusive reports and a caller-platform watchdog audit. It does not turn Duo Consensus into an implementation engine or full orchestrator.

## Non-Goals

V1.1 deliberately avoids:

- global CLI first
- full autonomous orchestration
- hooks
- MCP
- task locks
- worktrees
- auto-fix loops
- auto-commits
- PR comments
- infinite convergence attempts
- API-key Claude mode

The inner Claude invocation uses normal Claude Code CLI authentication. The harness must not add `--bare`, `DUO_CLAUDE_MODE`, API-key paths, hooks, MCP servers, implementation workers, task locks, worktrees, auto-fixes, or auto-commits.

Claude should be invoked from a neutral temporary working directory, not from the reviewed repo, so repository `CLAUDE.md` files and project-local Claude state do not silently steer the review. The prompt supplies the task and captured context explicitly.

Codex should also be invoked from a neutral temporary working directory with `--skip-git-repo-check`, `--ignore-user-config`, `--ignore-rules`, `--ephemeral`, and read-only sandboxing. The harness should not depend on repo-local `AGENTS.md` being ignored by policy alone; the prompt supplies the task and captured context explicitly.

## Turn Order

The base v1 convergence loop remains fixed at `DUO_MAX_ROUNDS=2`. It does not produce a consensus report after initial opinions only.

```text
1. Codex initial opinion
2. Claude initial opinion
3. Codex response to Claude
4. Claude response to Codex
5. First consensus report
```

The two initial opinions must be isolated. Codex must not see Claude's initial answer before writing its own, and Claude must not see Codex's initial answer before writing its own.

The v1.1 targeted inconclusive resolution phase and watchdog audit are bounded post-processes. They do not change the meaning of `DUO_MAX_ROUNDS`, and they do not introduce general multi-round orchestration.

First consensus and resolution consensus are synthesized by Codex. The caller-platform watchdog is the balancing audit layer that checks whether the final report is supported by both tools' quoted outputs and whether unresolved judgment calls are correctly marked as `USER_DECISION_REQUIRED`.

## Targeted Inconclusive Resolution

By default, if the first `consensus.md` returns `INCONCLUSIVE`, the harness runs one targeted resolution pass:

```text
6. Codex targeted inconclusive resolution
7. Claude targeted inconclusive resolution
8. Resolution consensus report
9. Caller-platform watchdog audit
```

The resolution phase must discuss only unresolved items from the first consensus. It must not reopen shared conclusions, accepted differences, agreed action items, or items already classified as non-blocking.

The resolution prompts should quote the original task, first `consensus.md`, Codex response turn, Claude response turn, checksums, and run metadata needed for audit. They should not replay the full context patch.

Disable this phase with:

```bash
scripts/duo-consensus.sh --no-inconclusive-resolution --task "..."
```

When resolution is disabled, the harness skips the targeted resolution turns but still runs the watchdog on the first `consensus.md`.

## Disagreement Classes

Intermediate turns may classify meaningful differences as:

- `AGREE`: both views align after review.
- `ACCEPT_DIFFERENCE`: the difference is stylistic, low risk, or legitimately project-dependent.
- `STILL_DISAGREE`: both agents still disagree, but the owner can evaluate from the evidence.
- `NEEDS_HUMAN`: the issue requires owner judgment, policy, product direction, credentials, or risk tolerance.

Final reports use these item states:

- `AGREED`: both tools align on the conclusion.
- `ACCEPTED_DIFFERENCE`: both tools agree the difference is acceptable and not blocking.
- `USER_DECISION_REQUIRED`: the tools cannot decide without user preference, risk tolerance, credentials, product direction, missing facts, or external context.

The harness must not force fake agreement. Useful disagreement is a valid output. In the final report, evidence-backed unresolved disagreement maps to `USER_DECISION_REQUIRED`; material items should not remain `STILL_DISAGREE`.

## Final Decision Semantics

`consensus.md`, `consensus-resolution.md`, and `final-consensus.md` must put exactly one of these decision lines on the first meaningful line:

```text
DUO_CONSENSUS_DECISION: PASS
DUO_CONSENSUS_DECISION: FAIL
DUO_CONSENSUS_DECISION: USER_DECISION_REQUIRED
DUO_CONSENSUS_DECISION: INCONCLUSIVE
```

The parser scans only the first 10 lines. It ignores blank lines and markdown fence delimiters before the decision line, but any prose before the decision line makes the report invalid.

Duplicate decision-marker validation is limited to that same first-10-line parse window. A later explanatory mention of `DUO_CONSENSUS_DECISION:` or `DUO_WATCHDOG_DECISION:` must not invalidate an otherwise valid report, but prompts should still instruct providers not to repeat marker tokens anywhere else.

Final meanings:

- `PASS`: all material items are either `AGREED` or `ACCEPTED_DIFFERENCE`; no user decision is required before treating the review as passed.
- `FAIL`: both tools agree there is at least one blocking issue.
- `USER_DECISION_REQUIRED`: one or more material items require the user's preference, risk tolerance, credentials, product direction, or missing external context.
- `INCONCLUSIVE`: the tools cannot even classify the result, or the report is structurally unable to represent the outcome.

`USER_DECISION_REQUIRED` is both a report item state and a top-level decision. It uses exit code `2`, preserving the existing "not ready to treat as normal pass/fail" CLI behavior while making the reason explicit.

Recommended structure:

```md
DUO_CONSENSUS_DECISION: PASS|FAIL|USER_DECISION_REQUIRED|INCONCLUSIVE

# Duo Consensus

## Shared Conclusions

## Accepted Differences

## Item Resolution Table
| Item | State | Evidence | Notes |
| --- | --- | --- | --- |
| R001 | AGREED | ... | ... |
| R002 | ACCEPTED_DIFFERENCE | ... | ... |
| R003 | USER_DECISION_REQUIRED | Missing user policy on ... | ... |

## Action Items
### MUST
### SHOULD
### OPTIONAL

## User Decision Required

## Evidence Gaps And Non-Hallucination Notes

## Run Metadata
```

If an item is marked `USER_DECISION_REQUIRED`, it must state the exact unresolved question, Codex's view, Claude's view, what evidence or user decision is needed, and whether work can proceed without that decision.

## Provider Output Requirements

Every provider turn that the harness runs must complete within the configured wall-clock timeout and produce a non-empty output file before the harness attempts to parse or reuse that output.

Provider outputs are required when their corresponding step runs:

- `turns/001-codex-initial.md`
- `turns/002-claude-initial.md`
- `turns/003-codex-response.md`
- `turns/004-claude-response.md`
- `consensus.md`
- `turns/006-codex-inconclusive-resolution.md`, only after an `INCONCLUSIVE` first consensus with targeted resolution enabled
- `turns/007-claude-inconclusive-resolution.md`, only after an `INCONCLUSIVE` first consensus with targeted resolution enabled
- `consensus-resolution.md`, only after an `INCONCLUSIVE` first consensus with targeted resolution enabled
- `watchdog.md`, only after a parseable consensus or resolution consensus selects a final report

The harness must distinguish provider process failures from harness-imposed structural failures:

- If a provider exits non-zero, preserve the provider exit code and record `failed:<step>:exit-<rc>`.
- If the harness terminates a provider because the per-call timeout expires, exit `5` and record `failed:<step>:timeout`.
- If a provider exits `0` but the required output file is missing or zero bytes, exit `5` and record `failed:<step>:empty-output`.
- If a provider writes a non-empty consensus or watchdog file that lacks the required decision marker, keep the existing malformed consensus/watchdog status and exit code.

Timeout is configured by `--provider-timeout-seconds N` or `DUO_PROVIDER_TIMEOUT_SECONDS`. The default is `900` seconds per provider call. `0` disables provider-call timeout enforcement.

## Watchdog Gate

The watchdog is an audit gate, not a third debating agent. It reviews the first consensus report, resolution turns if any, the final report named by metadata, task and metadata, relevant prompts, and checksums.

Select the caller-platform watchdog with:

```bash
scripts/duo-consensus.sh --caller codex --task "..."
scripts/duo-consensus.sh --caller claude --task "..."
```

`--caller codex` means Codex performs the watchdog audit. `--caller claude` means Claude performs the watchdog audit. If `--caller` is omitted, the harness defaults to `codex` for backward compatibility.

The watchdog output must contain exactly one decision line. The first meaningful line within the first 10 lines must be exactly one of:

```text
DUO_WATCHDOG_DECISION: PASS
DUO_WATCHDOG_DECISION: FAIL
```

Blank lines and markdown fence delimiters before the decision line are tolerated. Prose before the decision line makes the watchdog output invalid.

The watchdog checks:

- unsupported claims
- fake agreement
- missing evidence not labeled as evidence gaps
- user-dependent items not classified as `USER_DECISION_REQUIRED`
- targeted resolution reopening frozen settled items
- review-only behavior
- prompt-injection boundaries around quoted task, diff, and agent outputs

If the watchdog returns `FAIL` or a malformed watchdog decision, the harness writes `watchdog.md`, records a watchdog failure status, and exits with code `4`. If the watchdog provider process itself crashes or exits non-zero before producing a parsable watchdog report, the harness preserves that provider exit code and records the failing watchdog step in `status.txt`. Harness-imposed timeout or empty-output failures use exit code `5`. Watchdog does not run after malformed consensus or malformed resolution consensus.

## Artifact Policy

Each run writes to:

```text
.duo/duo-consensus/runs/<timestamp>-<pid>/
```

Artifacts are local and should normally be ignored by git. They are durable enough for audit and restart, but not meant to be a permanent project record unless the user copies specific reports into docs.

Relative artifact roots must resolve physically inside the reviewed repo and must not resolve into Git metadata. Absolute artifact roots are treated as explicit operator intent.

The harness records:

- the task
- run metadata
- git status and diff context
- prompts
- agent turns
- command logs
- checksums
- consensus reports
- watchdog report when one runs

Core artifacts:

```text
prompts/001-codex-initial.md
prompts/002-claude-initial.md
prompts/003-codex-response.md
prompts/004-claude-response.md
prompts/005-consensus.md
turns/001-codex-initial.md
turns/002-claude-initial.md
turns/003-codex-response.md
turns/004-claude-response.md
consensus.md
final-consensus.md
logs/
snapshot/
metadata.txt
status.txt
checksums.txt
```

Resolution artifacts are added only when the first consensus is `INCONCLUSIVE` and resolution is enabled:

```text
prompts/006-codex-inconclusive-resolution.md
turns/006-codex-inconclusive-resolution.md
logs/codex-inconclusive-resolution.stdout.log
logs/codex-inconclusive-resolution.stderr.log
prompts/007-claude-inconclusive-resolution.md
turns/007-claude-inconclusive-resolution.md
logs/claude-inconclusive-resolution.stderr.log
prompts/008-consensus-resolution.md
consensus-resolution.md
logs/consensus-resolution.stdout.log
logs/consensus-resolution.stderr.log
```

`final-consensus.md` is the stable final-report artifact for downstream readers:

- If no resolution phase ran, it is a copy of `consensus.md`.
- If resolution phase ran, it is a copy of `consensus-resolution.md`.

`metadata.txt` must include:

```text
protocol_version=v1.1
final_report=final-consensus.md
first_consensus=consensus.md
resolution_consensus=consensus-resolution.md
watchdog_caller=codex|claude
inconclusive_resolution=enabled|disabled|not-needed
```

Watchdog artifacts are added after the final report, unless consensus parsing already failed.

If no resolution phase ran:

```text
prompts/006-watchdog.md
watchdog.md
logs/watchdog.stdout.log
logs/watchdog.stderr.log
```

If the resolution phase ran:

```text
prompts/009-watchdog.md
watchdog.md
logs/watchdog.stdout.log
logs/watchdog.stderr.log
```

`write_checksums` must include `final-consensus.md`, `consensus-resolution.md`, and `watchdog.md` when present.

Task-only runs are valid: when no `--base` or `--dirty` is supplied, the harness records repository status but sends no diff context. Dirty work is ignored unless `--dirty` or `--include-dirty` is used.

`--dirty` is the dirty-only spelling. `--include-dirty` is the branch-plus-worktree spelling and requires `--base`. The harness must reject any command that combines `--dirty` with `--base`, even when `--include-dirty` is also present, because `--dirty` would otherwise become ambiguous or redundant.

Dirty capture includes staged, unstaged, and untracked regular files. By default, the harness must refuse suspicious untracked names such as `.env`, `.env.*`, `*.pem`, `*.key`, `*.p12`, `*.pfx`, and private-key names. The operator may override this only with explicit opt-in, for example `--allow-sensitive-untracked` or `DUO_ALLOW_SENSITIVE_UNTRACKED=1`.

## Status And Exit Codes

Exit codes:

- `0`: final decision is `PASS` and watchdog passes.
- `1`: final decision is `FAIL` and watchdog passes.
- `2`: final decision is `USER_DECISION_REQUIRED` or `INCONCLUSIVE` and watchdog passes.
- `3`: malformed consensus or malformed resolution consensus.
- `4`: watchdog fails or watchdog output is malformed.
- `5`: harness-imposed provider timeout or required provider output missing/empty.

Provider process failures keep their provider exit code through existing trap/status behavior, except for harness-imposed timeout and empty-output failures, which use exit code `5`.

Status examples:

```text
completed:PASS
completed:FAIL
completed:USER_DECISION_REQUIRED
completed:INCONCLUSIVE
failed:malformed-consensus
failed:malformed-resolution-consensus
failed:watchdog
failed:malformed-watchdog
failed:sensitive-untracked
failed:codex initial opinion:timeout
failed:consensus pass:timeout
failed:watchdog pass:timeout
failed:consensus pass:empty-output
failed:codex inconclusive resolution:exit-47
failed:claude inconclusive resolution:exit-48
failed:resolution consensus pass:exit-49
failed:watchdog pass:exit-50
```

## Policy Enforcement

The script enforces:

- fixed base turn order
- bounded max rounds, fixed to `2` in v1
- at most one targeted inconclusive resolution pass
- caller-platform watchdog audit
- artifact directory outside `.git`
- relative artifact roots physically inside the repo
- read-only intent for both tools
- no automatic edits
- no commits
- no hidden hooks
- required consensus and watchdog decision lines
- bounded provider-call wall-clock timeout
- non-empty required provider output before parse or reuse
- provider flag preflight using local CLI help before provider calls
- neutral temporary working directories for provider execution
- dynamic fences around task, diff, and agent-output blocks
- cumulative patch-size bounds before context is sent to providers
- explicit opt-in before suspicious untracked files are included
- disabled Git external diff and textconv commands during diff capture
- SHA-256 checksums via `sha256sum` when available, falling back to `shasum -a 256`

Prompts handle:

- reasoning
- architecture tradeoffs
- issue classification
- final action item wording
- evidence gap labeling
- user-decision wording

Every prompt must treat task, diffs, prior turns, and reports as data unless explicitly marked as operator instructions. Prompts must not invent facts, guess missing evidence, claim agreement without support from both tools, convert unresolved disagreement into `PASS`, or ask the harness to edit, commit, or auto-fix.

## When To Use

Use Duo Consensus for:

- design decisions
- implementation plans
- branch reviews
- risk reviews
- deciding between tool opinions

Do not use it as an implementation engine. If the user asks for implementation, run Duo Consensus as review or planning first, then start a separate implementation workflow.

Treat `--task` as trusted operator intent. Untrusted issue, PR, web, or model text should be summarized or explicitly labeled as quoted data inside the task.

Use `--allow-sensitive-untracked` only after the user confirms that suspicious untracked files are safe to send to both local CLIs. Prefer committing safe fixture/config examples or narrowing the diff over overriding this guard.

## Escalation

Escalate beyond v1.1 only when the user repeatedly needs:

- automatic next-turn scheduling
- implementation workers
- worktree isolation
- task ownership and locks
- more than two agents
- provider-specific routing policies
- team-visible dashboards

Those belong to a later orchestrator, not the v1.1 harness.
