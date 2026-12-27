---
feat_id: FEAT-OPTION-001
req_ids: [REQ-DATA-001, REQ-UX-001]
issues: []
canvases: []
done_when:
  - "The unchanged scripts/sync-api-contract.mjs regenerates tests/fixtures/stocks-openapi.json and src/types/stocksOpenApi.gen.d.ts from authenticated Stocks commit 03bf387fa294b436213819cd634447c8828a94f7, OpenAPI blob 66471ee7556809ab74b6a8ba997cf4ceed82a570. Against Solyra b2bfe346f93515da6f056979c3a95149139f1cb1 only the seven components listed in Design change; paths and operations are identical. The pinned STOCKS_OPENAPI_FILE contract check passes, and the normal unmodified npm run contract:check against actual Stocks main passes before Ready. New upstream drift outside these seven components is reported separately, not silently absorbed."
  - "src/hooks/useOptionsChain.ts requires metadata.sides_present and chain_state with the producer enums, retains optional nullable reason, and preserves all hook request/cache/retry behavior. src/types/optionsContract.typecheck.ts proves both-sided and one-sided generated responses are assignable to OptionsResponse and that omitting either required field is a type error; its two @ts-expect-error omission controls fail as unused directives on the old optional hand type. Existing schema-to-hand-type checks in src/types/assignability.ts remain active and npx tsc -b passes."
  - "src/mocks/optionsPartialChainContract.test.ts has named tests 'EOD and live mocks declare both sides and available chain state', 'unavailable grid and nodes mocks preserve null exposure totals', 'one-sided producer fixtures satisfy the merged seven-component contract', and 'complete and zero-valued metrics remain numeric'. EOD/live mocks validate against the new required fields; the grid/nodes test asserts total_gex and total_vex are null rather than relying only on a nullable schema that also accepts zero; all eight calls-only/puts-only chain, greeks, levels and grid fixture responses validate; genuine reported zero controls remain zero. The first two tests fail on the old mocks. All other mock fields and numeric complete-chain payloads remain unchanged, verified by a field-level comparison against Solyra b2bfe346f93515da6f056979c3a95149139f1cb1."
  - "npm test and npm run build pass with the regenerated contract, including unchanged src/mocks/contract.test.ts and src/components/options/gammaPresentation.test.ts. npm run e2e -- tests/options --trace off passes with supported Chromium and no production requests. The unchanged tests/options/one-sided-chain.spec.ts proves calls-only and puts-only unavailable rendering, absence of page errors and preservation of its five named screenshots. Existing reported-zero presentation controls remain green. Browser launch failures or skipped dependent tests do not satisfy this item."
  - "Matched full node scripts/docs-audit.mjs runs on the final branch and actual origin/main report no new branch findings, using the same authentic unexpired issue snapshot and successful normal live contract checks. Trusted BASE PR-mode spec gate, all required exact-head hosted checks, authenticated current-head CODE review and resolved required conversations pass under the existing review ledger; no public pull_request_target exception, check suppression, review-budget reset or fabricated receipt is used."
  - "One fresh plan bound to this approved spec and one implementation branch/PR record FEAT-OPTION-001 Status, Last reviewed and PR lineage, preserving earlier accurate catalog content. Only the owned files in Design change. The PR states that backend source merge is not deployment proof and leaves live deployment and deployed-consumer verification as separate authorized close-out, without ticking them as completed."
status: approved
supersedes: null
---

# Sync the merged partial-chain options contract

## Approval and scope

Teneika approved this separate contract-sync specification on 2026-12-27 at 14:11 ET: "Approve the contract-sync spec." The approved private packet SHA-256 is `fe44fa1aa1346d5b7acf96f09eac3052123a4c910edeb29c779beac4df286d19`; its draft spec SHA-256 is `3c6162f64f373de0c4317e6c62026de25df9ba64a97905a873f17df313f7baa3`. Only this admission record and status change from that approved text. This adds a narrow contract-sync spec; it does not amend or supersede the approved null-safe Profiles spec, rewrite its completed plan, or broaden the weekly docs PR. Implementation starts only after this approved specification merges through the normal review and CI process. Approval adds no review rounds and authorizes no deployment.

## Problem and pinned evidence

Stocks #1916 merged as `063f4bd680409e39e89908b442b04a1d836826eb`. Its merge is an ancestor of observed Stocks main `03bf387fa294b436213819cd634447c8828a94f7` (two subsequent commits). That main's `platform/api/openapi.json` blob is `66471ee7556809ab74b6a8ba997cf4ceed82a570`. The authenticated raw file's SHA-256 is recorded with implementation evidence; Git blob identity is the source admission check.

Solyra main `b2bfe346f93515da6f056979c3a95149139f1cb1` already contains #351's null-safe Profiles consumer. Its old vendored schema blob is `b32c5cd709a0b4f2fb0f669b7719c8e874205290`. The supported pinned contract check now exits 1, correctly reporting stale components. Its EOD/live mock chains omit the newly required fields; `MOCK_GRID_UNAVAILABLE` and `MOCK_NODES_UNAVAILABLE` still use zero exposure totals. Nullable JSON Schema alone cannot detect that semantic error because zero remains a valid number for available data.

The current backend `platform/api/routers/grid.py` blob `bf9529bae0dadf90fd1cd9ad4d6f89628652ba4a` emits null `total_gex` and `total_vex` in its unavailable envelope. An isolated execution of its pure helper confirmed that behavior; it is not a full API, database or deployed-site receipt.

## Non-goals and existing ownership

- Do not redo #351's rendering, fallback text, hook behavior or consumer tests. Its approved `2026-11-17-feat-option-001-null-safe-profiles.md` explicitly reserves this sync for a separate spec; that spec and completed plan stay unchanged.
- Do not fold this source/generated/mock change into #355, `docs/freshness-2026-12-21`, or change its 22-row mirror reconciliation. Keep its private tree and evidence intact.
- No backend, financial math, request routing, cache/retry, live provider, database, history, deployment, workflow/gate, dependency, registry-policy, AGENTS.md or CLAUDE.md change.
- No new GammaNodes runtime consumer or hand type. Validate its existing mock against the producer schema; do not invent a consumer to enlarge coverage.
- No unrelated replay, earnings, insights or ping contract changes. The existing ping spec permits description-only changes and the insights spec owns another capability; neither authorizes this sync.

## Approaches considered

1. Leave the old schema and mocks: rejected; the normal contract check is now correctly stale and unavailable mocks contradict the producer.
2. Add the sync to #351 or #355: rejected; #351 is complete and expressly excludes it, while #355 is documentation-only.
3. Chosen proposal: one additional FEAT-OPTION-001 spec with `supersedes: null`, then a fresh bound plan and implementation PR. Retain original review lineage; a new number grants no allowance.

## Design

Generate, never hand-edit, the two artifacts with the existing `scripts/sync-api-contract.mjs`. The supported pinned `STOCKS_OPENAPI_FILE` path may qualify authenticated committed inputs locally; it does not replace the normal live-main contract check or the audit's deliberately fixed live source.

Exactly seven schema components change from the pinned Solyra baseline:

| Component | Contract change |
|---|---|
| OptionsChainMetadata | Required `sides_present`: `both`, `calls_only`, `puts_only` |
| OptionsChainResponse | Required `chain_state`: `available`, `unavailable`; optional nullable string `reason` |
| OptionsMetrics | Required `put_call_ratio`, `total_gex`, `total_vex` accept null |
| GreeksResponse | Optional nullable string `reason` |
| GammaLevelsResponse | Required `total_gex` accepts null; optional nullable string `reason` |
| GammaGridResponse | Required `total_gex` and `total_vex` accept null |
| GammaNodesResponse | Required `total_gex` and `total_vex` accept null; optional nullable string `reason` |

Keep all paths, operations and unrelated components unchanged. The exact-generator private probe changed generated types by 26 additions and 8 deletions; this is existing preparation evidence, not a substitute for checking the final committed output.

Make `OptionsResponse.metadata.sides_present` and `OptionsResponse.chain_state` required in `src/hooks/useOptionsChain.ts`; retain all runtime hook code. The separate local mock interface in `src/mocks/options.ts` must use those same required fields (or the shared wire type). Both current EOD/live mock chains contain calls and puts, so add `sides_present: 'both'` and `chain_state: 'available'`, preserving their metadata source distinction and every existing numeric row. Change only unavailable grid/nodes exposure totals from zero to null. Retain all other envelope keys, reasons, arrays and spot semantics. Do not turn real zero exposures into missing data.

Use the existing one-sided producer fixture unchanged for eight schema checks and existing presentation/browser regressions. Record its historical producer pin honestly. The new null-envelope assertion is explicit; successful schema validation alone is insufficient evidence of null semantics. Retain generated-to-hand-type assignability checks already covering chain, greeks, levels and grid; add only the compile-time omission controls necessary to prove the newly required fields.

Owned implementation paths:
- `tests/fixtures/stocks-openapi.json` and `src/types/stocksOpenApi.gen.d.ts`, generator output only.
- `src/hooks/useOptionsChain.ts`, type declarations/comments only.
- `src/mocks/options.ts`, the two chain mocks/local wire interface and unavailable grid/nodes totals only.
- New `src/mocks/optionsPartialChainContract.test.ts` and `src/types/optionsContract.typecheck.ts`.
- `docs/superpowers/plans/2026-12-27-feat-option-001-partial-chain-contract-sync.md`, a fresh plan bound here.
- Only the FEAT-OPTION-001 row of `docs/product/02-FEATURE-CATALOG.md` for status/date/PR lineage, retaining accurate prior content.

Existing `src/types/assignability.ts`, `gammaPresentation` implementation/tests, browser specs, fixtures and all other files remain unchanged. If final compilation reveals another necessary owner/file change, report the exact boundary for approval rather than silently widening this list.

Capacity: n/a; frontend contract/type/mock alignment adds no production workload, provider call, schedule or backend query.

## Evidence carried forward and remaining gates

Preparation at the pinned Solyra main: 50 tests passed across `gammaPresentation.test.ts` and `src/mocks/contract.test.ts`; the latter used the old vendored schema. Nine independent current-schema controls passed: eight historical one-sided fixture responses and the current pure grid unavailable helper output. The unchanged generator's private sync then pinned check passed; the repository's old snapshot remained stale. None is final implementation acceptance.

Chromium headless shell revision 1234 was absent: one warmup failure and four dependent tests not run. No screenshots or browser pass are claimed. Full docs audit remains blocked by the normal live-main contract transport. Hosted spec-gate previously failed startup with zero jobs; no protection exception is proposed.

Before spec publication, the existing owner confirms exclusive publication ownership and reconstructs/reserves the aggregate and external review budget across related work. Known #355 receipts belong to #355 and are not reused as this spec's review. Unknown local history is not zero. Follow current AGENTS.md and CLAUDE.md, including current-head review and ordinary CI, for both admission and implementation. Approval of this document alone does not supply extra review rounds.

## Risks and close-out

A schema-only sync can pass with false-zero unavailable mocks; explicit semantic tests prevent that. Required-field changes can reveal incomplete fixtures; scope must not be widened silently. Upstream may move again; recheck ancestry and exact schema identity before publication and separate unrelated drift. Missing browser or live audit evidence remains a blocker.

Source merge, frontend build/publication, deployed API revision and actual deployed unavailable rendering are distinct stages. This spec authorizes no deployment or production mutation. Any later authorized rollout must identify the exact backend and frontend images and verify unavailable and complete-chain rendering without treating historical fixture checks as live proof.
