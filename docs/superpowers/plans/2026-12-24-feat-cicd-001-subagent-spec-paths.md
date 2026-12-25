---
feat_id: FEAT-CICD-001
spec: docs/superpowers/specs/2026-12-24-feat-cicd-001-subagent-spec-paths.md
branch: fix/feat-cicd-001-subagent-spec-paths
pr: null
status: ready
---

# Subagent files name the Playwright specs where they are: implementation plan

> For agentic workers: use superpowers:subagent-driven-development or superpowers:executing-plans.
> Every task cites a spec section and the done_when item it advances.

## Task 1: rewrite the 19 flat-layout lines
Spec: § Design, all four bullets. Advances done_when[0], done_when[1] and done_when[2].
- [ ] Run `git grep -n -E 'tests/[^/ `]*\.spec\.ts' -- .claude/agents .claude/commands` (expect 19 lines in five files)
- [ ] Replace each literal path with its real location, each glob with `tests/*/*.spec.ts`, and each new-spec
      template with the page-folder form, in `code-reviewer.md`, `impact-analyzer.md`, `js-code-tester.md`,
      `playwright-tester.md` and `test-coverage-analyzer.md`
- [ ] Run the same grep again (expect no output)
- [ ] `ls` every literal spec path the five files now name (expect each to exist)
- [ ] Commit: `fix(agents): point subagent files at the per-page spec folders`

## Task 2: close
Spec: § Done when. Closes done_when[3] and done_when[4].
- [ ] Update the 02-FEATURE-CATALOG row (Last reviewed, and this PR in the PRs column)
- [ ] Docs audit reports nothing new over origin/main (`node scripts/docs-audit.mjs`)
- [ ] `python3 scripts/gate/spec_gate.py --pr origin/main`
