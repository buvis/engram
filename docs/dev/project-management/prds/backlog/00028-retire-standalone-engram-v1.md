---
default_model: opus
model_tier_rationale: Retirement edits active distribution and CI after checking a cross-repository compatibility contract.
eligibility: "gh api --silent 'repos/buvis/gems/contents/docs/dev/project-management/prds/done/00199-engram-port-benchmark-v1.md?ref=master' && gh api -H 'Accept: application/vnd.github.raw' 'repos/buvis/gems/contents/docs/dev/project-management/meta/engram-cutover-verification.md?ref=master' | grep -qx 'production_cutover: passed' && gh api -H 'Accept: application/vnd.github.raw' 'repos/buvis/gems/contents/docs/dev/project-management/meta/engram-benchmark-verification.md?ref=master' | grep -qx 'real_machine_bench: passed' && gh api repos/buvis/engram --jq .archived | grep -qx false"
---

# Engram port Phase 6: retire standalone Engram

Source: [Gems Engram retirement plan](https://github.com/buvis/gems/blob/master/docs/dev/project-management/discovery/00163-engram-port-plan.md#retirement) and Gems PRD 00199 (Phase 5).

## Overview

### Problem Statement

After the Gems command and machine benchmark pass their exit checks, maintaining a second installable Engram would leave two owners and two sources of truth.

### Target Users

Engram users, agent integration maintainers, and maintainers of the archived evaluation evidence.

### Success Metrics

- Every retained retirement check has evidence from the installed Gems version and the relevant repos.
- The retirement branch `feature/retire-standalone-engram` passes CI, and its README points to Gems and identifies the last runnable standalone revision.
- The eval artifacts and project history are preserved. No retirement task mutates the production data directory.

## Functional Decomposition

### Capability: Readiness evidence

#### Feature: Verify cutover and benchmark evidence

- **Description**: Prove every item in the retained retirement checklist before removing active product files.
- **Inputs**: Gems Phase 5 on master, recorded Phase 4 and Phase 5 operational evidence, pinned consumer tests and the currently installed executable provenance.
- **Outputs**: Retirement evidence with commit hashes, CI runs and checked contract rows.
- **Behavior**: Re-check that Phase 5 is done on Gems master, the installed executable is owned by Gems, all consumer references moved and DB preservation checks passed. A failed premise stops retirement and is recorded with evidence. Use the Phase 4 hash record for the historical comparison. Keep production data untouched: never open the live production DB.

### Capability: Standalone archive tree

#### Feature: Stop standalone distribution

- **Description**: Remove active standalone product code and tests from the retirement tree after recording provenance.
- **Inputs**: The last runnable Git revision and the verified migration evidence.
- **Outputs**: A README directing users to buvis-gems[engram] and locating archived eval and project history.
- **Behavior**: Re-check the tracked product/test inventory, outstanding changes and archive paths. Record the exact runnable Git revision before editing. Remove the standalone package and command metadata with the retired product code. Keep eval and project history in place and explain how to read or replay them from the preserved revision. Leave machine files alone.
- **Which revision**: The parity baseline is commit e413696. The Gems port, its golden fixtures and the production DB's chunk cache keys all come from that commit with tree-sitter 0.26.1, tree-sitter-language-pack 1.25.2 and sqlite-vec 0.1.9. Master moved to tree-sitter-language-pack 1.28.0 in commit b9efd5a, which the port never tested. Tag commit e413696 as `standalone-final` and name it in the README as the revision to replay. Mention the later dependency-only commits separately. `uv tool install` ignores `uv.lock`, so the README's replay command installs from the tag with explicit pins `tree-sitter==0.26.1`, `tree-sitter-language-pack==1.25.2` and `sqlite-vec==0.1.9`.

### Capability: Archive validation

#### Feature: Verify and hand off archival

- **Description**: Validate the retirement tree and prepare the irreversible repository archive action.
- **Inputs**: Retirement branch `feature/retire-standalone-engram`, README and tracked evidence.
- **Outputs**: Green CI on the retirement branch, a reviewable archive candidate, and an attended hand-off in the evidence file: merge the branch to `master` (the default landing page then points to Gems), then archive the GitHub repo after a separate explicit approval.
- **Behavior**: Replace the standalone product CI in `.github/workflows/test.yml` with the inline archive check that the Phase 2 task names. Push the retirement branch, dispatch CI on it and record the run URL in the evidence file. The loop never merges the branch to `master`. Re-check the branch against the checklist. The GitHub archive action remains a separate attended step with explicit approval. Known limit: once the GitHub repo is archived, Actions stop running, so the archive check guards the tree only until then.

## Structural Decomposition

### Repository Structure

```text
docs/dev/project-management/meta/engram-retirement-verification.md  # Readiness evidence
README.md  # Standalone archive tree
pyproject.toml  # Standalone archive tree
uv.lock  # Standalone archive tree
src/engram/  # Standalone archive tree
tests/  # Standalone archive tree
eval/  # Standalone archive tree
docs/dev/project-management/  # Standalone archive tree
.github/workflows/test.yml  # Archive validation
README.md  # Archive validation
docs/dev/project-management/meta/engram-retirement-verification.md  # Archive validation
```

### Module: Readiness evidence

- **Maps to capability**: Readiness evidence
- **Responsibility**: Check the Gems and consumer evidence against the original retirement criteria.
- **Exports**: A tracked evidence checklist with exact unresolved blockers.
- New symbols: `engram-retirement-verification.md`

### Module: Standalone archive tree

- **Maps to capability**: Standalone archive tree
- **Responsibility**: Retire standalone product files while keeping the archive and its evidence readable.
- **Exports**: Archived README and the last runnable source commit reference.

### Module: Archive validation

- **Maps to capability**: Archive validation
- **Responsibility**: Make retirement verifiable and prepare the separate hosting handoff.
- **Exports**: The inline archive check in `.github/workflows/test.yml`, passing CI on the retirement branch, and the attended merge and GitHub archive hand-off.

## Dependency Graph

### Foundation Layer (Phase 0)

- **Readiness evidence**: Depends on Gems Phase 5 landing and both operational verification records.

### Core Layer (Phase 1)

- **Standalone archive tree**: Depends on Readiness evidence.

### Integration Layer (Phase 2)

- **Archive validation**: Depends on Standalone archive tree and Readiness evidence.

## Implementation Phases

### Phase 0: Foundation

**Goal**: Resolve every prerequisite before editing the standalone code.

**Tasks**:

- [ ] Create the retirement branch, then verify the retained retirement checklist against current Gems and consumer evidence in `docs/dev/project-management/meta/engram-retirement-verification.md`. Premise: `gh api repos/buvis/engram --jq .archived` prints `false`; if it does not, record the blocker and stop (no deps) - Acceptance: `git switch -c feature/retire-standalone-engram` ran on `master` before the evidence file was created, `git branch --show-current` prints `feature/retire-standalone-engram`, and the evidence file records the branch start commit as `<base>`. All later commits of this PRD land on that branch. The evidence file holds a commit or run reference for every checklist row in `## Retained retirement criteria`, from the sources that section's evidence bullets name, except the CI row and the README row, which Phase 2 records. A failed prerequisite records the blocker and stops the next phase.

**Exit Criteria**: The operational evidence verifies cutover, the benchmark and executable ownership.

### Phase 1: Core

**Goal**: Remove the standalone distribution from the active tree.

**Tasks**:

- [ ] Prepare archive tree and README. Premise: the Phase 0 evidence still holds, the pre-retirement revision reaches the old product and tests, and the target tree contains no unpublished user changes. Re-check immediately before editing and stop on drift (depends on: Phase 0) - Acceptance: the tag `standalone-final` points at commit e413696 and is pushed. In a temporary worktree of that tag, `uv sync --locked` and `uv run pytest -q --ignore=eval` pass, and the result is recorded in the evidence file. Active standalone package metadata is gone, and `git diff --exit-code --diff-filter=DMR <base> -- eval docs/dev/project-management ':(exclude)docs/dev/project-management/prds' ':(exclude)docs/dev/project-management/autopilot' ':(exclude)docs/dev/project-management/meta/project-capsule.md'` reports nothing, where <base> is the master commit recorded in the evidence file before the first retirement edit.

**Exit Criteria**: The archive explains how to install Gems and locate preserved evidence.

### Phase 2: Integration

**Goal**: Verify the retirement branch and prepare the hosting operation.

**Tasks**:

- [ ] Replace the standalone CI job in `.github/workflows/test.yml` with an inline archive check, push the retirement branch, run CI on it and write the attended hand-off. Premise: if `gh workflow run` is refused, stop and report; use no workaround (depends on: Phase 1) - Acceptance: `.github/workflows/test.yml` keeps its workflow_dispatch trigger, and its one job runs these commands after checkout: `git ls-files --error-unmatch eval/goldset.yaml eval/sources.json docs/dev/project-management/prds/done/00001-engram-core-v1.md`, `grep -qF 'buvis-gems[engram]' README.md`, `grep -qF 'standalone-final' README.md` and `grep -qF 'e413696' README.md`. `git push origin feature/retire-standalone-engram` succeeds. `gh workflow run test.yml --ref feature/retire-standalone-engram` dispatches a run. When the run is listed, `gh run list --workflow test.yml --branch feature/retire-standalone-engram --limit 1 --json databaseId --jq '.[0].databaseId'` prints its id, and `gh run watch <id> --exit-status` exits 0. The evidence file records the run URL (CI row) and the README check result (README row). It ends with a numbered attended hand-off: 1. Merge `feature/retire-standalone-engram` to `master`. 2. Check that the default landing page of `buvis/engram` points to Gems. 3. Archive the GitHub repo only after a separate explicit approval.

**Exit Criteria**: The retirement candidate can be reviewed without a live store or tool change. GitHub archiving requires a separate explicit approval.

## Test Strategy

### Critical Scenarios

- **Happy path**: All Gems port checks are present → Expected: the archived tree points users to Gems and retains the standalone revision.
- **Edge case**: Eval replay needs the retired package → Expected: the former runnable revision supplies it without changing the archived evidence.
- **Error case**: An install or DB preservation check is missing → Expected: retirement stops with the failing criterion recorded.

## Risks

- Loss of reproducibility: keep an exact runnable revision and all evaluation and project-history files.
- Premature archive: require passing retirement CI and the separate approval before marking the GitHub repo archived.

## Retained retirement criteria

The following checklist is reproduced verbatim from the Gems plan. Its Gems settings symbols are prerequisites supplied by Phase 2.

Evidence for rows that cannot be read literally (review of 2026-11-29, Gems `docs/dev/project-management/reviews/engram-port-backlog-review-2026-11-29.md`):

- "`~/.local/share/engram/` ... same file list and DB SHA-256 as before Phase 4": the DB changes in normal use after the cutover. The evidence is the before/after hash and file list in Gems `meta/engram-cutover-verification.md`, taken around the read-only status probe. Never compare against the live DB at retirement time.
- "Every consumer ... points at `new reference`": rows whose new reference is "unchanged" pass as they are. Check only the rows that change: the install (`~/.local/bin/engram` owned by buvis-gems), the agent-skills review-work-completion fallback sentence and the agent-plugins engram README install line.
- Contract rows (`query` through `memory migrate`): the evidence is the matching case in Gems `tests/tools/engram/fixtures/cli_contract.json`, whose header records source commit e413696, plus its passing CI run.
- "`engram bench` runs on this machine ...": the evidence is the line `real_machine_bench: passed` in Gems `meta/engram-benchmark-verification.md`.

Evidence for the remaining rows (backlog review of 2026-12-10):

- Suite rows ("Corpora, registry, attribution and worktree resolution", "Code chunking", "Embedding server lifecycle"): the evidence is the passing Gems master CI run (run URL and commit).
- The two production-DB rows ("Empty-code cache migration ... `empty_sources` unchanged" and "Store ports cleanly: the production DB opens ..."): the evidence is the results recorded in Gems `meta/engram-cutover-verification.md` (the read-only status probe, no rebuild, unchanged DB SHA-256). This PRD never opens the live production DB.
- "CI is green on the branch ..." and "The engram repo README says it is archived ...": Phase 2 records these two rows, from the CI run on `feature/retire-standalone-engram` and its README check. Phase 0 does not.

```markdown
| row | classification | reason | code-only |
|-----|-----------------|--------|-----------|
| `query` | port | Core recall command; consumers parse its output. | no |
| `index` incremental | port | Catchup runs bare `engram index`. | no |
| `index --rebuild` | port | Documented recovery path. | no |
| `index --reembed-code` | port | Documented vector refresh. | no |
| `index --backfill-code` | port | Module-context rollout. | no |
| `lookup` | port | Exact symbol lookup. | no |
| `status` | port | Catchup and probe rely on it. | no |
| `harvest` | port | Catchup harvests reviews. | no |
| `pack` | port | Autopilot review stage. | no |
| `mcp` | port | engram plugin MCP server. | no |
| `nudge` | port | engram plugin hooks. | no |
| `memory check` | port | Repository-memory validator. | no |
| `memory migrate` | port | Memory migration. | no |
| Corpora, registry, attribution, worktrees | port | What gets indexed and who owns it. | no |
| Code chunking | port | Code corpus content and cache keys. | no |
| Empty-code cache migration | port | Store-open migration. | yes |
| Embedding server lifecycle | port | Engram-owned llama-server. | no |
| Store and model fail-loud | port | Same DB, no rebuild. | no |
| Config file | redesign | `buvis-engram.yaml` via `EngramSettings`. | no |
| `[pack]` budget config | redesign | Into `EngramSettings.pack`. | yes |
| Existing `config.toml` values | redesign | Detect, print YAML, exit 1. | no |
| CLI layer | redesign | Click, byte-identical machine output. | no |
| Write lock | redesign | Windows-safe. | no |
| Python floor and lint | redesign | 3.11, mypy strict, ruff. | no |
| Main test suite | redesign | `tests/tools/engram/`. | no |
| CI workflow | redesign | gems CI. | no |
| Installation | redesign | `buvis-gems[engram]`. | no |
| README | redesign | gems tool docs. | no |
| `eval/` tooling | drop | Stays in archive. | no |
| Model harness | redesign | Per-machine `engram bench` with committed quality table. | no |
| `private` test | drop | Stays in archive; data kept on disk. | no |

- [ ] Every row above is classified, and every row with `code-only` = no has its test/doc/config follow-up landed.
- [ ] `query` ports cleanly: contract test replays `engram query --scope repo "<q>" -k 5` and `--scope portfolio --corpus findings` with byte-identical TSV.
- [ ] `index` incremental ports cleanly: bare `engram index` in a registered repo indexes repo scope; unchanged content embeds nothing.
- [ ] `index --rebuild` ports cleanly: rebuild on a temp store swaps atomically, keeps findings, refuses while harvest holds the lock.
- [ ] `index --reembed-code` ports cleanly: prints `re-embedded N code chunks` and replaces only vectors.
- [ ] `index --backfill-code` ports cleanly: engram PRD 00015's tests pass in gems.
- [ ] `lookup` ports cleanly: `--name` and `--file` output and exit 1 on no match match the standalone.
- [ ] `status` ports cleanly: `status --scope repo` outside a registered repo prints `not inside a registered repo` on stderr; stale/dead exits 1.
- [ ] `harvest` ports cleanly: per-file `path<TAB>outcome<TAB>count` lines and exit codes match.
- [ ] `pack` ports cleanly: autopilot's exact `pack --cycle ID --prd ABS --capsule ...` call prints the absolute pack path first and writes `docs/dev/tmp/engram-pack-ID.md` with `## Findings precedent`.
- [ ] `mcp` ports cleanly: `initialize`, `tools/list` (`engram_query`), `tools/call` match the standalone.
- [ ] `nudge` ports cleanly: all four hosts emit identical JSON/text; `ENGRAM_NUDGE=off` and `ENGRAM_PACK_FILE` behave the same; exit is always 0.
- [ ] `memory check` ports cleanly: violation TSV and exit codes match.
- [ ] `memory migrate` ports cleanly: dry-run TSV, `--apply` writes and rollback match.
- [ ] Corpora, registry, attribution and worktree resolution port cleanly: engram's corpora, memory-attribution and worktree tests pass in gems.
- [ ] Code chunking ports cleanly: chunks for the engram test fixtures equal the standalone's, so unchanged files are not re-chunked on the production DB.
- [ ] Empty-code cache migration ports cleanly: opening the production DB leaves `empty_sources` unchanged.
- [ ] Embedding server lifecycle ports cleanly: spawn, reuse and stop tests pass; non-loopback endpoints are rejected.
- [ ] Store ports cleanly: the production DB opens without a model-mismatch error and without a rebuild.
- [ ] Every consumer listed in the Consumer Cutover table now points at `new reference`, and no code still references `current reference`.
- [ ] CI is green on the branch that removes `~/git/src/github.com/buvis/engram` product code.
- [ ] `~/.local/bin/engram` resolves into the buvis-gems uv tool, and `uv tool list` no longer shows a standalone `engram`.
- [ ] `~/.local/share/engram/` (DB, `eval/sources/`, `backups/`) is untouched: same file list and DB SHA-256 as before Phase 4.
- [ ] `engram bench` runs on this machine without private data, and `engram bench --apply` writes only `~/.local/.config/buvis/buvis-engram.yaml`.
- [ ] The engram repo README says it is archived and points at buvis-gems; archiving the GitHub repo is a user hand-off (irreversible-ish, needs explicit approval).
```
