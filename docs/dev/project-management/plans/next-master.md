# Worktree plan: engram, master

Follow-ups of the backlog review of 2026-12-10. Report: `docs/dev/project-management/audit-results/backlog-review-2026-12-10.md`.

1. Wait for the `eligibility` check of PRD 00028 to pass
   State 2026-12-13: not met. Gems PRDs 00197, 00198 and 00199 are in the Gems `prds/backlog/`.
   The check needs: Gems PRD 00199 in `prds/done/` on Gems master, the attended marker lines `production_cutover: passed` and `real_machine_bench: passed`, and a GitHub repo that is not archived.
   A batch that starts before this skips the PRD and runs nothing.
2. Run the batch: PRD 00028 (retire standalone engram)
   Start: `autoclaude` in this checkout.
   Phase 0 creates the branch `feature/retire-standalone-engram`. The switch is not tested: check that the run continues on that branch.
   On that branch the plan file is `next-feature-retire-standalone-engram.md`.
3. Attended: merge `feature/retire-standalone-engram` to master and check the landing page
4. Attended: archive the GitHub repo, after a separate approval
