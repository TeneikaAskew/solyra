---
feat_id: FEAT-CICD-001
req_ids: [REQ-GOV-001]
issues: []
canvases: []
done_when:
  - "git grep -n -E 'tests/[^/ `]*\\.spec\\.ts' -- .claude/agents .claude/commands prints nothing on the PR head (the pattern matches any spec path, glob or template that sits directly under tests/)"
  - "Every literal spec file path the five changed subagent files name exists on the PR head (ls), every glob they give for specs has the form tests/*/*.spec.ts, and every template for a new spec has the form tests/<page>/<name>.spec.ts"
  - "The implementing PR changes only .claude/agents/code-reviewer.md, impact-analyzer.md, js-code-tester.md, playwright-tester.md and test-coverage-analyzer.md, the FEAT-CICD-001 catalog row and its own plan; in those five files it changes only the lines that name a spec path, glob or template, or the spec count"
  - "python3 scripts/gate/spec_gate.py --pr origin/main passes on the PR head, and node scripts/docs-audit.mjs reports nothing new over origin/main"
  - "The FEAT-CICD-001 row in docs/product/02-FEATURE-CATALOG.md records the implementing PR and a current Last reviewed"
status: approved
supersedes: null
---

# Subagent files name the Playwright specs where they are

## Problem

`CLAUDE.md` says every Playwright spec lives under `tests/<page>/` and that no spec sits at the
`tests/` root. On `origin/main` at `1541b7b` that is true: `git ls-files 'tests/*.spec.ts'` lists 50
spec files and none is directly under `tests/`.

Five subagent files still describe the old flat layout. A grep for any spec path, glob or template
directly under `tests/` (`tests/[^/ `]*\.spec\.ts`) finds 19 lines:

- `code-reviewer.md`: 74 (`npx playwright test tests/<affected>.spec.ts`).
- `impact-analyzer.md`: 73 (`ls tests/*.spec.ts`), 175 and 198 (`tests/journal.spec.ts`,
  `tests/journal-onestop.spec.ts`).
- `js-code-tester.md`: 34 (E2E "lives in `tests/*.spec.ts`").
- `playwright-tester.md`: 3 (description: the glob, and `tests/gamma-levels.spec.ts` in its
  example), 15 ("`tests/*.spec.ts` (25 files, one per page/feature)"), 23, 24, 99 and 220
  (`tests/dashboard.spec.ts`), and 191 (the template "Write `tests/<page>.spec.ts`").
- `test-coverage-analyzer.md`: 3 (description), 19, 26 (`ls tests/*.spec.ts | wc -l`), 84
  (`ls tests/*"$name"*.spec.ts`, which searches the root only), 85 (the advice to "add
  tests/$name.spec.ts"), 89 (`tests/navigation.spec.ts`) and 162.

None of the named files exists at those paths. The real ones are
`tests/journal/journal.spec.ts`, `tests/journal/journal-onestop.spec.ts`,
`tests/dashboard/dashboard.spec.ts`, `tests/shared/navigation.spec.ts` and
`tests/shared/gamma-levels.spec.ts`. A shell glob `tests/*.spec.ts` matches nothing, so the `ls`
commands list no specs, the route check on line 84 reports every new route as a gap, and the two
templates tell an agent to create a spec at the root.

## Non-goals

- No rule in `CLAUDE.md` or `AGENTS.md` changes, and no other line of the five subagent files.
- No test, spec or source file moves.
- The stocks repository has its own spec for its instruction files.

## Approaches considered

- Rewrite each path and glob to the per-page layout (chosen): the smallest change that makes every
  quoted command find its files.
- Replace the examples with prose that names no file: loses the copy-and-run commands the agents use.

## Design

One PR on `fix/feat-cicd-001-subagent-spec-paths`, changing only the 19 lines above:

- `tests/journal.spec.ts` becomes `tests/journal/journal.spec.ts`, `tests/journal-onestop.spec.ts`
  becomes `tests/journal/journal-onestop.spec.ts`, `tests/dashboard.spec.ts` becomes
  `tests/dashboard/dashboard.spec.ts`, `tests/navigation.spec.ts` becomes
  `tests/shared/navigation.spec.ts`, `tests/gamma-levels.spec.ts` becomes
  `tests/shared/gamma-levels.spec.ts`.
- The glob `tests/*.spec.ts` becomes `tests/*/*.spec.ts`, in prose and in the two `ls` commands, and
  the route check `ls tests/*"$name"*.spec.ts` becomes `ls tests/*/*"$name"*.spec.ts`, so it finds a
  spec in any page folder.
- The templates for a new spec name the page folder: `tests/<page>.spec.ts` becomes
  `tests/<page>/<page>.spec.ts`, `tests/$name.spec.ts` becomes `tests/$name/$name.spec.ts`, and
  `tests/<affected>.spec.ts` becomes `tests/<page>/<affected>.spec.ts`.
- `playwright-tester.md` line 15 drops the file count and says one folder per page, with
  cross-cutting specs in `tests/shared/`, as `CLAUDE.md` does.

Capacity: n/a, solyra runs no workload and these files are read by agents and reviewers only.

## Risks

- A rewritten path could be wrong. The second `done_when` item has a reviewer `ls` each one.
- An unrelated line could change. The third `done_when` item limits the diff to the 19 lines.

Owner approval: given on 2026-12-24 as "implement all the changes", on the prompt audit report and
its proposed diff. The audit's diff named 8 of these 19 lines. The rest are the same stale layout:
7 found when the grep was rerun on `origin/main`, and 4 (a fifth file, a second path on one line and
the two templates and route check) raised by review of this spec on 2026-12-25. That widening needs
the owner's approval before this PR merges.
