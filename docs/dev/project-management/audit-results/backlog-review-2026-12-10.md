# Backlog review - engram - 2026-12-10

Verdict: GO (0 Blocking open; Blocking 1-3 closed in the apply pass and Blocking 4-7 in the decision walk, see "Decisions applied"). 00028 still waits on its `eligibility` check.

Mode: report-only. Steps 8-9 (interactive resolution, apply pass) did not run. No PRD was edited.

The backlog holds one PRD. Its `eligibility` check is unmet today (see Grounding notes), so a drain would skip it and run nothing. The Blocking findings must be fixed before the gate opens.

## Map

| # | PRD | template | lines | subsystems | depends on | verdict |
|---|-----|----------|-------|------------|------------|---------|
| 00028 | `00028-retire-standalone-engram-v1.md` | standard (plus one extra section, `## Retained retirement criteria`) | 224 | README, packaging (`pyproject.toml`, `uv.lock`), `src/engram/`, `tests/`, CI (`.github/workflows/test.yml`), evidence file in `meta/` | Gems PRD 00199 in `done/` on Gems master; attended marker lines `production_cutover: passed` and `real_machine_bench: passed` (via `eligibility`); Gems 00197 and 00198 before those | FIX |

Frontmatter: `default_model: opus`, `model_tier_rationale`, `eligibility`. All three are recognized keys with valid values. The outer double quotes on `eligibility` are stripped by `cli/eligibility.py` (`_unquote`), and the command runs with `shell=True`, so its pipes work.

## Inventory and mechanical checks

- `backlog/` holds only `00028-retire-standalone-engram-v1.md`. Name shape is valid. No stray file.
- `wip/` and `hold/` do not exist. `done/` holds 00001-00007 and 00010-00016. Intake holds processed 00010 and 00013. `discovery/` holds one unnumbered research file. Number 00028 is unique across all of them. Numbers 00008, 00009 and 00017-00027 moved to Gems (commits `41538bd`, `e413696`).
- Citation check (`check_links.py --root . --json`): 250 findings in total, zero in `prds/backlog/` or `prds/wip/` of this repo. The script does not resolve URLs or paths in another repo; those were checked by hand (Blocking 1).
- Grounding check (`ground_prd.py`): 1 row, status `ok`, 0 blocking, 0 unverified.

## Findings

### Blocking

- [00028] D Grounding / citation: the `Source:` line links to `https://github.com/buvis/gems/blob/master/docs/dev/project-management/discovery/00161-engram-port-plan.md#retirement`. On Gems `origin/master` (local ref, tip `9ed1eca`, 2026-12-10) that file does not exist. The plan is `discovery/00163-engram-port-plan.md`; `00161` is now `00161-engram-qa-handoff.md`. -> fails as: stall (an implementor premise check trips on the dangling pointer). Fix: change `00161-engram-port-plan.md` to `00163-engram-port-plan.md` in the `Source:` line.
- [00028] B Executability: "Which revision" says "the README's replay command installs from the tag with explicit pins for those three packages", but the paragraph names two packages only (tree-sitter 0.26.1, tree-sitter-language-pack 1.25.2). The third pin is not stated. Gems 00198 (Rollback) names it: `sqlite-vec==0.1.9`, which matches `uv.lock` at `e413696`. -> fails as: wrong-TDD lock-in (the test author invents the third pin, or asserts two). Fix: replace "explicit pins for those three packages" with "explicit pins `tree-sitter==0.26.1`, `tree-sitter-language-pack==1.25.2` and `sqlite-vec==0.1.9`", and add sqlite-vec 0.1.9 to the sentence that lists the baseline versions.
- [00028] B/C Executability: Phase 1 Acceptance says "`git diff --exit-code` against the pre-retirement revision reports no changes under eval or in retained project history outside this PRD and its evidence." The autopilot loop itself writes under `docs/dev/project-management/` during this PRD: the PRD moves `backlog/` -> `wip/` -> `done/`, catchup rewrites `meta/project-capsule.md`, and the loop adds `designs/`, `reviews/` and `autopilot/` files (every done PRD here has them). The criterion cannot pass as written, and "pre-retirement revision" has no fixed commit. -> fails as: rework thrash (the reviewer runs the command, it fails, the implementer cannot make it pass). Fix: pin the base to the commit recorded in the evidence file before the first edit, and give the exact command, for example `git diff --exit-code --diff-filter=DMR <base> -- eval docs/dev/project-management ':(exclude)docs/dev/project-management/prds' ':(exclude)docs/dev/project-management/autopilot' ':(exclude)docs/dev/project-management/meta/project-capsule.md'`. The filter lets the loop add files and forbids deletion, change or rename of retained ones.
- [00028] B Executability: Phase 2 Acceptance says "required CI passes on the retirement branch". The PRD names no branch, no trigger and no command. `.github/workflows/test.yml` runs only on push to `master`, on a pull request to `master`, and on `workflow_dispatch`, so a pushed branch alone starts no run. The Success Metric "The default landing page points to Gems" also needs the change on `master`, and no task merges it. -> fails as: rework thrash (the criterion has no headless check that both implementer and reviewer can run). Fix: name the branch (`feature/retire-standalone-engram`), state the trigger and check (for example `gh workflow run test.yml --ref feature/retire-standalone-engram`, then `gh run watch --exit-status`, with the run URL written to the evidence file), and state who merges to `master` (the loop, or the attended hand-off).
- [00028] B Executability: the archive integrity check has no exact contract. The feature says "keep a check that verifies the archive pointers and retained artifacts"; the task says "Replace the standalone CI test entry with an archive integrity check"; the Acceptance says "archived roots remain tracked, and README names Gems and the runnable revision". "Archive pointers", "retained artifacts" and "archived roots" are not defined, and no file for the check is in the Repository Structure. After Phase 1 the repo has no `pyproject.toml` and no `tests/`, so the test author has no stated place or runner for tests. -> fails as: wrong-TDD lock-in. Fix: state the check as commands in the task line, for example: the workflow job runs `git ls-files --error-unmatch eval/goldset.yaml eval/sources.json docs/dev/project-management/prds/done/00001-engram-core-v1.md`, then `rg -q 'buvis-gems\[engram\]' README.md`, `rg -q 'standalone-final' README.md` and `rg -q 'e413696' README.md`; and say that the check lives inline in `.github/workflows/test.yml`.
- [00028] B/C Executability: Phase 0 Acceptance says "the named report contains a commit or run reference for all applicable landed checks". "The named report" is not named in the task line (the tree names `docs/dev/project-management/meta/engram-retirement-verification.md`). "Applicable" is not defined. The four evidence bullets under `## Retained retirement criteria` cover the data-dir row, the consumer row, the contract rows and the bench row. They do not cover: "Corpora, registry, attribution and worktree resolution", "Code chunking", "Embedding server lifecycle", "Empty-code cache migration ... opening the production DB leaves `empty_sources` unchanged", "Store ports cleanly: the production DB opens ...", "CI is green on the branch that removes ... product code" and "The engram repo README says it is archived". The last two are outputs of Phases 1-2 and cannot hold in Phase 0. The two production-DB rows read as "open the production DB", which conflicts with "Keep production data untouched". The Success Metric requires evidence for every row. -> fails as: rework thrash (reviewer and implementer disagree on which rows Phase 0 must prove and how). Fix: name the file in the task line; add evidence bullets for the uncovered rows (suite rows: the passing Gems master CI run; the two production-DB rows: the recorded results in Gems `meta/engram-cutover-verification.md`, never a new open of the live DB); state that the CI row and the README row are recorded by Phase 2.
- [00028] E Collisions (cross-repo): Gems 00198, attended runbook step 12 (added in Gems commit `9ed1eca`, 2026-12-10), says "Archive the `buvis/engram` GitHub repo, so one copy of the code remains." That step sits in the cutover runbook, before Gems 00199 and before this PRD. This PRD needs a writable remote: it pushes the tag `standalone-final` and the retirement branch and runs CI. It also says "GitHub archiving requires a separate explicit approval" after the retirement candidate exists. If the user follows the Gems runbook, every push from this PRD is rejected. -> fails as: order break (this PRD needs a state that an earlier-ordered step removes). Fix: either change Gems 00198 step 12 to "after Engram PRD 00028 is done", or append ` && gh api repos/buvis/engram --jq .archived | grep -qx false` to this PRD's `eligibility` and add the same premise to Phase 0.

### Non-blocking

- [00028] A Compliance: 224 lines, over the ~200 split rule. About 70 lines are the verbatim checklist. A split is not useful (three tightly coupled phases). The checklist is a prose tax on every task estimate; only the Phase 0 task needs it.
- [00028] A Compliance: `## Retained retirement criteria` is not a heading of `assets/standard.md`. It comes after the last template heading, so the template order still holds.
- [00028] A Compliance: the fenced checklist holds 25 lines that start with `- [ ]`. `cli/policy.py` counts task lines with `^- \[[ x]\]` and does not skip fences, so `check-plan` sees 28 PRD task lines, not 3. The expansion-ratio rule becomes weaker for this PRD (the 15-task ceiling still holds). Fix: indent the fenced checklist or change the bullets to `- ( )` with a note that the text is otherwise verbatim.
- [00028] C Coherence (path rule): the Repository Structure lists directories (`src/engram/`, `tests/`, `eval/`, `docs/dev/project-management/`) and lists `README.md` and the evidence file twice. The lane classifier ignores directory entries. The PRD stays in the `full` lane, which is right for it.
- [00028] C Coherence: tracked top-level files with no stated disposition: `CHANGELOG.md`, `renovate.json`, `LICENSE`, `.gitignore`, `.claude`, `.herdr`. The changelog rule needs a `CHANGELOG.md` entry for the removal, and that file is not in the tree. Fix: add `CHANGELOG.md` to the tree and state keep or remove for `renovate.json`.
- [00028] C Coherence (one name per thing): the PRD uses "last runnable standalone revision", "last runnable Git revision", "exact runnable Git revision", "pre-retirement revision", "runnable revision", "former runnable revision" and "preserved revision". Two things exist: the replay baseline `e413696` (tag `standalone-final`) and the master commit before the first retirement edit. Fix: use two fixed terms.
- [00028] D Grounding: "Mention the later dependency-only commits separately." Since `e413696`, master also changed `src/engram/client.py` (commit `df9b0e8`, a three-line comment) and `.github/workflows/test.yml`. Master now pins tree-sitter-language-pack 1.29.0 (the PRD says 1.28.0 in `b9efd5a`, which is true but no longer the latest). Fix: write "later commits (dependency updates and one comment-only source change)".
- [00028] B Executability: Phase 1 Acceptance runs `uv run pytest -q --ignore=eval` at the tag. `tests/test_harness.py:302` is marked `private` and needs `~/.local/share/engram/eval/sources`. CI uses `-m "not private"`. The command passes only on a machine with the private archive. Fix: add `-m "not private"`, or state that the private archive is a premise.
- [00028] B Executability: "In a temporary worktree of that tag" gives no location. The unattended write-scope fence allows the repo, `<repo>/docs/dev/tmp`, `$TMPDIR` and `/tmp` only. The global worktree convention (`~/git/src/worktrees/engram/...`) is outside that set. Fix: write "a temporary worktree under `$TMPDIR`, removed after the check".
- [00028] C Coherence: Feature "Verify and hand off archival" outputs "the explicit approval handoff for GitHub archiving" with no file or format. Fix: say that the hand-off is a numbered section in the evidence file or in the README.
- [00028] H Goal alignment: `meta/project-capsule.md` (2026-11-16) still says "nothing left in backlog/" and describes a standalone CLI. Catchup refreshes it; no PRD edit needed.

### Questions

- [00028] Who merges the retirement branch to `master`: the unattended loop, or the user after review? The Success Metric about the default landing page depends on the answer.
- [00028] Which statement is the intent for archiving the GitHub repo: Gems 00198 runbook step 12 (at cutover), or this PRD (after the retirement candidate, with separate approval)?
- [00028] Does Gems `meta/engram-cutover-verification.md` record the `empty_sources` and model-match results that the two production-DB rows need? If not, which evidence closes those rows without a new open of the live DB?
- [00028] Should the evidence file carry a marker line (like `production_cutover: passed` in Gems) so that later checks can read a result from it?

## Reshapes

- None. One PRD; no merge, split or renumber is proposed. The 224-line size is accepted (see Non-blocking).

## Gaps

- Cross-repo order is recorded only in prose. Nothing in this PRD's `eligibility` protects it from an early GitHub archive (Blocking 7).
- No task or hand-off moves the retirement tree to `master` (Blocking 4, Question 1).
- The Gems repo still cites "port plan 00161" in its own `AGENTS.md`; the plan file is `00163-engram-port-plan.md`. Out of scope here; fix it in Gems.
- No strategic gap inside engram: after this PRD the repo is an archive. `/assess-evolution` is not recommended for this repo.

## Grounding notes

- `e413696` exists ("docs(engram): transfer held QA PRDs to Gems", 2026-11-24). At that commit `pyproject.toml` pins `tree-sitter-language-pack==1.25.2`, and `uv.lock` holds tree-sitter 0.26.1 and sqlite-vec 0.1.9. Confirmed.
- `b9efd5a` moved tree-sitter-language-pack to 1.28.0. Confirmed. Master is now at 1.29.0.
- No tag `standalone-final` exists yet. The PRD is not already implemented: `src/engram/`, `tests/`, `pyproject.toml`, `uv.lock` and `.github/workflows/test.yml` are all tracked.
- The checklist in `## Retained retirement criteria` matches the Gems plan (`00163-engram-port-plan.md`, section "Retirement") for the table and the checkbox lines that were compared.
- Eligibility state on Gems `origin/master` (local ref): `prds/done/00199-engram-port-benchmark-v1.md` is absent (00197, 00198 and 00199 are in `backlog/`), and `meta/engram-cutover-verification.md` and `meta/engram-benchmark-verification.md` are absent. The check is unmet. A drain skips this PRD and leaves it in `backlog/`.
- The marker names and file names in `eligibility` match what Gems 00198 and 00199 say the attended steps write.
- Gems `reviews/engram-port-backlog-review-2026-11-29.md` exists.

## End state after this batch

If the PRD runs after its fixes, engram becomes a read-only archive tree: a README that points to `buvis-gems[engram]`, the tag `standalone-final` at `e413696` as the replay baseline, `eval/` and the project history kept, product code, tests and packaging removed, and CI reduced to an archive integrity check. One owner (Gems) remains for the product. Still open after the batch: the merge to `master` if the loop does not do it, and the attended GitHub archive action. With today's text, the batch would stop in review on criteria that cannot pass.

## Frontmatter tuning

| PRD | suggestion | why |
|-----|------------|-----|
| 00028 | keep `default_model: opus` | Destructive blast radius and a cross-repo evidence check; the escalator table in create-prd step 5.6 applies. |
| 00028 | extend `eligibility` with a not-archived check on `buvis/engram` | Prevents a run against a read-only remote (Blocking 7). |
| 00028 | consider `catchup: force` | The capsule is from 2026-11-16 and predates the port; a forced catchup re-grounds the session. |

## Checks skipped or not verified

- Steps 8-9 of the skill did not run (report-only).
- `eligibility` was not executed. Its state was read from the local Gems checkout (`origin/master` ref), not from live GitHub.
- The `Source:` URL was checked against the local Gems `origin/master` ref, not fetched from GitHub.
- `check_links.py` does not resolve URLs or other-repo paths; Gems paths in the PRD were checked by hand, except `tests/tools/engram/fixtures/cli_contract.json` (not checked; Gems 00197 is not built yet).
- The agent-skills fallback sentence, the agent-plugins README install line, `~/.local/bin/engram` ownership and `uv tool list` were not checked. They are execution-time premises of Phase 0.
- Whether the unattended permission profile lets the loop run `git push origin standalone-final`, `gh workflow run` and `gh run watch` was not tested.
- The tests at `e413696` were not run in a worktree.
- Lens D ran inline (one PRD); no sub-agents were used.

## Decisions applied

Apply pass of 2026-12-10 (text fixes that need no user decision). The report-only run above edited no PRD; this pass edited `00028-retire-standalone-engram-v1.md` only.

- Blocking 1 [00028] `Source:` link: applied. `00161-engram-port-plan.md` -> `00163-engram-port-plan.md`. Verified: Gems `origin/master` (local ref) holds `discovery/00163-engram-port-plan.md` and `00161-engram-qa-handoff.md`.
- Blocking 2 [00028] third pin: applied. The baseline sentence now lists sqlite-vec 0.1.9, and the replay sentence names the three pins. Verified: `uv.lock` at `e413696` holds tree-sitter 0.26.1, tree-sitter-language-pack 1.25.2 and sqlite-vec 0.1.9.
- Blocking 3 [00028] Phase 1 `git diff` criterion: applied as proposed (pinned `<base>`, `--diff-filter=DMR`, three excludes). Known limit: the exclude of `docs/dev/project-management/prds` also removes `prds/done/` from the check, so a deleted or changed done PRD passes it. A narrower exclude (`prds/backlog` only) would keep `prds/done/` covered; author decision.
- Blocking 4 [00028] CI on the retirement branch: deferred. Needs the user (who merges to `master`; Question 1).
- Blocking 5 [00028] archive integrity check contract: deferred. Needs the user (the exact check content is an author choice).
- Blocking 6 [00028] Phase 0 evidence rows: deferred. Needs the user (Question 3).
- Blocking 7 [00028] early GitHub archive in Gems 00198 step 12: deferred. Needs the user (Question 2).

Re-run after the edits: `ground_prd.py` gives 1 row, `ok`, 0 blocking, 0 unverified. `check_links.py` gives 7 rows for the PRD (lines 4, 9, 62, 72, 157). All are Gems paths or the evidence file that the PRD creates; the script does not resolve them. The line 9 row now names `00163-engram-port-plan.md`, which exists in Gems.

### Decision walk 2026-12-10

The user decided Blocking 4-7; this pass applied the decisions to `00028-retire-standalone-engram-v1.md` and to Gems 00198 step 12. 00028 is now READY.

- D6, Blocking 4 [00028] CI and merge: applied. Branch `feature/retire-standalone-engram`: the installed autopilot 0.10.0 loop works on the checked-out branch and names no per-PRD branch (only `fast-track/<item>` park branches and wave lanes). Phase 0 creates the branch before the evidence file, so `<base>` precedes it. Phase 2 pushes the branch, runs `gh workflow run test.yml --ref feature/retire-standalone-engram`, reads the id with `gh run list --workflow test.yml --branch feature/retire-standalone-engram --limit 1 --json databaseId --jq '.[0].databaseId'`, runs `gh run watch <id> --exit-status` and records the run URL; a refused `gh workflow run` stops the task with no workaround. The landing-page metric moved to the attended hand-off at the end of the evidence file (merge to `master`, check the landing page, archive after separate approval). Verified: `test.yml` has `workflow_dispatch` (l.8), and the new acceptance requires the workflow to keep it.
- D7, Blocking 5 [00028] archive check: applied. The Phase 2 Acceptance names the inline commands for `.github/workflows/test.yml`: `git ls-files --error-unmatch eval/goldset.yaml eval/sources.json docs/dev/project-management/prds/done/00001-engram-core-v1.md` and `grep -qF` for `buvis-gems[engram]`, `standalone-final` and `e413696` in `README.md`. `grep` over `rg`: today's workflow installs ripgrep only for the product suite that this job replaces. `test.yml` was already in the tree; the Archive validation Module now exports the check. The known limit (Actions stop once the GitHub repo is archived) is in the Feature Behavior. Verified: the three files are tracked on master.
- D8, Blocking 6 [00028] evidence: applied. The Phase 0 task names the evidence file `meta/engram-retirement-verification.md` by its full repo path. New evidence bullets: suite rows use the passing Gems master CI run; the two production-DB rows cite Gems `meta/engram-cutover-verification.md`, and the PRD says the live DB is never opened; Phase 2 records the CI and README rows. The cutover file does not exist yet on Gems `master` or `origin/master` (local refs); `eligibility` already tests it, so nothing was added to the chain.
- D9, Blocking 7 [00028] order with Gems: applied. `eligibility` now ends with `&& gh api repos/buvis/engram --jq .archived | grep -qx false`; autopilot 0.10.0 `cli/eligibility.py` runs the string with `subprocess.run(..., shell=True)`, so the pipe works. The Phase 0 task carries the same premise. Gems 00198 step 12 now archives the repo only after Engram PRD 00028 is done; `feature/bim-naive-timezone` does not change that file.

Re-run after the walk: `ground_prd.py` gives 7 rows, all `ok`, 0 blocking, 0 unverified. One `unresolved` row (`workflow_dispatch`: the checker's `rg` skips `.github/`) was fixed by dropping the backticks. `check_links.py` gives 8 rows for the PRD; the new one (l.116) is the evidence file that the PRD creates.
