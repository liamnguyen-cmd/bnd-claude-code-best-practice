# Example run — the loop applied to a real B&D task

A worked pass of the 9-step loop over a **real, recorded** Keystone task (the
2026-07-25 commercial tender fill for issued estimate #23 — facts from
`KEYSTONE_TRACKER.md`; nothing here is invented). The same shape applies to a
proposal draft, an outreach batch, or a site analysis — only the deliverable changes.

**The ask (raw):** "Produce the client tender for commercial estimate #23 from the
new `.dc.html` master."

## The loop, step by step

| # | Step | What actually happened |
|---|------|------------------------|
| 1 | Load project memory | Read `CLAUDE.md` (§1 invariants — pricing only via the governed engine, no HBCF on commercial, Director-only issue/send), `KEYSTONE_TRACKER.md` "Now / next 5", `ROADMAP.md` Stage 6. |
| 2 | Align before executing | Confirmed scope with the user: estimate #23, commercial type, real master received (Stage 6 gate). **Definition of Done:** a filled `.dc.html` whose total reconciles to the governed engine figure **to the cent**, soft fields surfaced as `review_flags`, no state change. |
| 3 | Vertical slices | One estimate end-to-end (governed data → fill → verified document), not "map all templates first". The remedial and residential types were their own slices on other days. |
| 4 | Small instruction packets | The fill adapter, the endpoint guard, and the test suite were separate prompts — never one monolith. |
| 5 | Delegate noise | The template cheat-sheet trawl and tracker history sweep went to a subagent; only the field-mapping conclusions came back into context. |
| 6 | Verify with a real loop | Recomputed the total independently against the engine: **#23 → $164,849.52, reconciled to the cent**; template checked field-by-field; gating suite `test_tender_fill_commercial` (25 checks) added to CI. "Looks right" was not accepted. |
| 7 | Manage context | Research phase compacted before the build phase; a wrong fill approach was rewound and re-prompted, not argued with in place. |
| 8 | Ship small and clean | One squash-merged PR for the single-type slice (PR #205), not a three-type mega-change. |
| 9 | Compound the learning | Tracker Done-log entry appended (never overwritten); the "% -of-trades doesn't match true-margin" correction became a standing rule (Option A: margin/contingency as explicit governed lines). |

## The close-out report (the mandatory 4-part format)

> **Outcome:** Commercial `.dc.html` master registered into the fill-service;
> estimate #23 fills to a client-ready tender.
> **Verification evidence:** filled total $164,849.52 reconciles to the governed
> engine total to the cent; 25-check gating suite green in CI; soft fields emitted
> as `review_flags`, none silently filled.
> **Memory update:** `KEYSTONE_TRACKER.md` Done log entry 2026-07-25 (+ Stage 6
> closed in the stage table); correction recorded as the Option A standing rule.
> **Next gate:** Director reviews the render and presses Send — the system never
> sends (§1.7).

## Anti-patterns this run avoided

- Guessing the commercial margin/contingency presentation → **stopped and asked**;
  the Director chose Option A (§1.8: never bluff).
- Building all three tender types horizontally before verifying any one end-to-end.
- Closing the task without the tracker update — a task that ships without updating
  project memory is not finished (step 9).
