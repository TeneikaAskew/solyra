---
feat_id: FEAT-JOURNAL-001
req_ids: [REQ-JOURNAL-001, REQ-DATA-001, REQ-UX-001, REQ-ACCESS-001]
issues: [76, 143]
canvases: []
done_when:
  - "src/lib/tradePlan.test.ts passes the tests 'accepts a CALL with three rising targets above entry and a stop below', 'accepts a PUT with three falling targets below entry and a stop above', 'names a target on the wrong side of entry', 'names a stop on the wrong side of entry', 'names a target that does not go further than the one before', 'names a gap when target 2 is set without target 1', 'names an exit before the entry', 'names a negative price', 'accepts an entry price of zero' and 'an unparseable price is an error, never a zero'"
  - "tests/journal/journal-trade-plan.spec.ts passes with every /api call intercepted: an open CALL typed into Add Trade with targets 1 to 3 and a stop, and no exit, sends one POST whose take_profits holds the three prices in order and whose stop_loss is set, with no exit_date, exit_time or exit_price key; a closed trade sends all three exit keys; a target below entry on a CALL, a stop above it, a negative price, target 2 without target 1 and an exit before the entry each keep Save disabled and show the reason beside the field; every field is found by its label"
  - "tests/journal/journal-levels.spec.ts passes: on /journal the Prev day and Gamma switches are off at first and send no levels request; Prev day on draws four reference lines read from data-level-lines; Gamma on draws the king, gate, flip and balance lines of the fixture and shows the snapshot date; while gamma loads the page says so; a 500 or an empty response shows an unavailable message naming the level set and draws no line; Gamma is not offered for a ticker without an options chain; ChartsPage draws the same lines from the same fixture as before"
  - "tests/journal/journal-marking.spec.ts passes: after each placed point data-draft-lines goes up by one and the toolbar shows that point's price; five clicks 150 ms apart on different prices place five points; a target click below a CALL entry is refused with the reason and the step does not move; Skip works without a keyboard at 390x844; a failed save shows the server's reason with Retry and Discard, keeps the marked prices, and Retry sends the same body; the view changes to My journal only after a save succeeds; a failed exit and a failed delete each show an error and leave the trade in the list"
  - "The three new specs save before and after screenshots with page.screenshot: add-trade-form.png, add-trade-invalid.png, journal-levels-on.png, journal-levels-unavailable.png, marking-draft-lines.png and marking-save-failed.png; the before state is the same page on main"
  - "npm run build, npm test, npm run contract:check and npm run e2e -- tests/journal tests/charts --trace off pass, and npm run lint reports no problem that origin/main does not"
  - "tests/journal/journal-trade-plan.cloud.spec.ts, run against the deployed site, signs in, adds an open trade with three targets and a stop, finds it after a reload, turns both level switches on, and deletes the trade it made; its output is posted on the PR"
  - "node scripts/docs-audit.mjs reports no finding that origin/main does not, python3 scripts/gate/spec_gate.py --pr origin/main is clean, and the FEAT-JOURNAL-001 catalog row shows a current Status and Last reviewed and lists the PR"
status: draft
supersedes: null
---

# Journal: enter a full trade plan and see levels while marking it

## Approval and scope

DRAFT, waiting for the owner's review. The owner asked on 2026-12-25 to mark up and add trades they would take, with
targets 1, 2 and 3 and stops, and to turn levels on in the journal, and then asked for this draft of step 1. Step 1 is
solyra only: the API already accepts and returns every field used here. Step 2 (stocks first, then solyra) is separate:
see Non-goals.

Two choices below are the draft's, not the owner's:

1. **Levels**: previous day's high, low, open and close, plus the gamma levels. These are what `/charts` already draws.
2. **Trades not taken**: no "planned" label yet. An open trade is already left out of win rate and returns until it is
   closed. A label that keeps a closed one out too needs an API change (see Non-goals), so it goes to step 2.

## Problem

Checked on the live site on 2026-12-25, signed in as the staging test account. Marking works: a CALL with three targets
and a stop saved, was still there after a reload, and was deleted afterwards. These parts do not work:

- **The Add Trade form has no target or stop fields**, and Save stays disabled without an exit price
  (`src/routes/JournalPage.tsx`, `emptyForm`, `useAddTrade` and the form). A trade still open cannot be typed in.
  `JournalTradeCreate` (stocks `platform/api/routers/journal.py`) already takes an optional exit, `stop_loss` and up to
  three `take_profits`.
- **The journal chart has no level switches.** `ChartsPage.tsx:443-495` builds these lines; JournalPage passes no
  `extraPriceLines`.
- **Points are not drawn while marking.** `TradeMarkingChart` never draws `marking.tempTrade`, so targets appear only
  after the trade is saved.
- **Quick clicks are lost.** lightweight-charts 5.2.1 treats a second click within 500 ms of the first as a possible
  double-click and sends no click event for it, wherever it lands (`_private__mouseUpHandler`). Clicks 400 ms apart were
  dropped; clicks 900 ms apart were not.
- **Impossible plans save.** A CALL with targets below its entry was accepted. The form takes negative prices, and an
  exit before the entry (solyra issue 143).
- **Failures are silent.** A failed mark, exit or delete shows nothing, and a failed mark has already switched the view
  and thrown the marked prices away (solyra issue 76).
- **Form labels name no field** for a screen reader (solyra issue 143).
- **Escape is the only way to skip a target**, so a phone user cannot.

## Non-goals

- Editing the targets, stop or notes of a saved trade. PATCH only closes a trade today; step 2.
- Refusing impossible trades on the server (stocks issue 1312). Step 2. Until then only this page checks them.
- A "planned" label. `source` is free text, so the API would accept one, but the shared Examples list only leaves out
  `replay`, so an admin's planned trades would be shown to everyone as examples. Step 2, with that query changed.
- ATR, playbook and signal levels.
- Issues 207 to 210 (storage line, export banner, loading copy, examples age), and any change to imports.
- Any new endpoint, and any financial math: the page compares the user's own prices, it computes none (Rule 5).

## Approaches considered

1. Extend the Journal page and reuse the chart page's level lines through one shared builder. Chosen: one place defines
   each line, and the API needs no change.
2. Copy the level code into JournalPage. Rejected: two copies would drift.
3. Send journal users to `/charts` for levels. Rejected: journal marking was moved off that page on purpose, and the
   owner asked for levels in the journal.

## Design

**Plan check, `src/lib/tradePlan.ts` (new, pure).** Takes direction, entry, targets, stop and exit, and returns a list
of `{ field, message }`. Used by the form and by marking, so both apply the same rules:

- For a CALL, targets are above entry and rise, and the stop is below entry. For a PUT, the reverse.
- Targets fill in order. `take_profits` is a list, so a lone target 2 would be stored as target 1.
- A negative or unparseable price is an error. An entry of `0` is still accepted, as issue 143 asks.
- An exit is not before the entry.

**Add Trade form.** Moves to `src/components/journal/AddTradeForm.tsx`, since JournalPage is already about 1000 lines.
Adds Target 1, Target 2, Target 3 and Stop, all optional. A checkbox, "I have exited this trade", is off by default and
shows the three exit fields. When it is off, the request leaves the exit keys out. Save is disabled while the plan check
reports anything, and each message sits beside its field. Labels use `htmlFor` and `id`. A failed save shows the
server's reason and keeps the form open with its values.

**Levels.** `src/lib/chartLevels.ts` (new) holds the line builder moved out of ChartsPage, unchanged, and the list of
tickers with gamma. The journal toolbar gets two switches, Prev day and Gamma, using `useReferenceLevels` and
`useGammaLevels` for the charted session. Both start off. A request is sent only when its switch is on. Beside the
switches the page shows one of: loading; the date the levels are from; or "Gamma levels unavailable for this session"
with the reason. A missing level draws no line and never a zero. `TradeMarkingChart` reports the lines it was given as
`data-level-lines`, because a test cannot read the canvas.

**Marking.**

- `TradeMarkingChart` draws the entry, targets and stop placed so far, reported as `data-draft-lines`. The toolbar shows
  their prices.
- While marking is on, clicks come from the chart container's own click event, turned into a time and price with
  `timeScale().coordinateToTime` and `series.coordinateToPrice`. This avoids the library's double-click wait. Outside
  marking nothing changes. A drag to pan must not place a point.
- A click the plan check refuses keeps the current step and says why.
- The toolbar gets a Skip button that does what Escape does for targets and the stop.
- `/charts` shares this component, so its replay marking gets the same fixes.

**Errors.** A mark, exit or delete that fails shows a `role="alert"` message with the server's reason. A failed mark
keeps its values and offers Retry and Discard. The view switches to My journal when the save succeeds, not before.

**Tests.** The unit and Playwright files are named in `done_when`. Existing journal specs that fill the exit fields
directly now tick the checkbox first; no assertion is weakened.

Capacity: n/a, solyra runs no workload. The level requests are ones `/charts` already sends, one per switch, ticker and
session.

## Risks

- **Gamma can be slow.** On 2026-12-25, eight live gamma requests took from 1 to 13 seconds, except IWM and SPY for
  2026-12-01, which had not answered after 25 seconds. The page must show loading and stay usable for marking. Making
  the endpoint faster is stocks work and is not part of this.
- **Gamma can carry hindsight.** The levels come from that session's own options snapshot, which may be later in the day
  than the entry being marked. The page shows the snapshot date. Whether it is an end-of-day snapshot was not checked.
- **Touch.** Whether the chart library suppresses the browser's click event after a tap was not checked. The plan checks
  this first; the 390x844 test covers it.
- **Shared chart.** The click change also reaches `/charts`, so the charts specs run in `done_when`.
- **A late stop.** A stop already moved into profit is refused when logging an older trade, because the field means the
  stop planned at entry.
