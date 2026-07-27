---
name: bnd-project-execution
description: >
  The Beams & Dreams core project execution loop — the standard operating procedure for
  running any multi-step B&D task with Claude. Use it for construction project delivery,
  estimating and proposal work, outreach campaigns, operational automation, and
  second-brain/Obsidian record-keeping — whenever a task spans more than one step, touches
  project records, or will be repeated on future jobs. Apply it even when the user doesn't
  name it: any "start this project task", "draft this proposal", "analyse this site/job",
  or "clean this up and record it" request should run through this loop.
when_to_use: Every multi-step B&D task across all current and future projects — not one-off single-step questions.
---

# B&D Project Execution — the core operating loop

Distilled from the B&D NotebookLM operating corpus (2026-07). This is how B&D runs
AI-assisted work: plan first, execute in verified vertical slices, keep context lean,
and compound every learning back into project memory. The whole point is that the same
loop applies to a construction proposal, an estimating task, an outreach batch, or a
codebase change — the deliverable changes, the loop does not.

## Required inputs

1. The task ask, in the user's words (raw — do not paraphrase it away).
2. The project's memory: its `CLAUDE.md` (or equivalent rulebook) and its `notes/` /
   second-brain directory if one exists.
3. Any governing constraints for that project (invariants, approval gates, rate
   libraries, templates). If a required real source is missing — a template, a rate,
   a sample — say so and stop. Never invent one.

## The loop — run these steps in order, every time

1. **Load project memory first.** Read the project's `CLAUDE.md` and `notes/` (second
   brain) before doing anything. Check for path-scoped rules (`.claude/rules/`,
   descendant `CLAUDE.md` files). Work that ignores existing project patterns is vibe
   work and produces coin-flip quality — the corpus's core finding.

2. **Align before executing.** Interview the user (use `AskUserQuestion`) until scope,
   units, and the Definition of Done are unambiguous. Enter plan mode for anything
   non-trivial. A plan is only complete when it states both the implementation *and how
   the result will be verified*. For genuinely new initiatives, end research with an
   explicit **GO/NO-GO** call before planning. Planning first raises success rates
   roughly 2–3x on hard tasks.

3. **Decompose into vertical slices.** Break the plan into thin slices that each cross
   every layer of the deliverable (e.g. data → calculation → document, or research →
   draft → client-ready output) so each slice is testable end-to-end on its own. Never
   phase work horizontally (all research, then all drafting, then all checking) — that
   defers integration failures to the end.

4. **Keep each instruction packet small.** Give the model fewer than ~40 instructions
   per prompt; split anything larger. Monolithic prompts get instructions silently
   skipped.

5. **Delegate noise, parallelize independence.** Ask before each noisy step: *"Do I need
   this tool output again, or just the conclusion?"* If just the conclusion — a bulk
   research sweep, a document trawl, a compliance lookup — send it to a subagent so only
   the synthesis returns. Run independent slices in parallel (3–5 worktrees/sessions);
   it is the single biggest throughput unlock.

6. **Verify every deliverable with a real feedback loop.** Numbers: recompute
   independently (script or engine) and reconcile to the cent. Documents/proposals:
   check against the governing template and Definition of Done, field by field.
   Web/UI: drive it in a browser. A closed verification loop is worth 2–3x in output
   quality — "it looks right" is not verification.

7. **Manage context deliberately.** Keep usage in the smart zone (below ~30–40% of the
   window). When an approach fails, **rewind to before the failure and re-prompt with
   what was learned — never argue the model out of a bad path in-place** (correction
   pollutes context with the failure itself). Mid-task bloat: `/compact` with a focus
   hint. New task: `/clear` and hand-write the brief.

8. **Ship small and clean.** Prefer small, reviewable increments (~100–150 line median
   for code PRs; the same spirit for documents — issue one section confirmed correct
   over five sections unchecked). Squash-merge to keep history linear. Commit as tasks
   complete, not in one end-of-day lump.

9. **Compound the learning — mandatory close-out.** Before ending the task:
   - Append findings to the project changelog / run log — **append, never overwrite**.
   - Convert any correction the user made into a permanent rule in the project's
     `CLAUDE.md` or `notes/` ("one-time correction → standing rule").
   - Update status boards/trackers the project maintains.
   A task that ships work without updating project memory is not finished.

## Output format — every completed task reports

1. **Outcome** — what was delivered, stated plainly.
2. **Verification evidence** — what was checked and how (reconciled figures, template
   match, test/browser result). If verification failed or was skipped, say so.
3. **Memory update** — the changelog/learnings entry made and any rule added.
4. **Next gate** — the next human decision or approval required, if any.

## Guardrails — do not

- **Do not execute without an approved plan** on multi-step work. If implementation
  starts diverging from the plan, stop and return to planning — do not push forward.
- **Never guess.** If data is missing or a source call fails, report it and stop.
  Fail closed; do not improvise values, rates, clauses, or client facts.
- **Keep humans on the gates.** High-risk, financial, and client-facing actions
  (approve, issue, pay, send) stay human-approved. Defer to each project's own
  invariants (e.g. the Keystone `CLAUDE.md` §1) — this skill never overrides them.
- **Do not outsource taste.** The human owns aesthetics, ethics, and final judgment
  on anything a client sees.
- **Never overwrite history** — changelogs, run logs, and done-logs are append-only.
- **Do not let project memory bloat.** Keep any `CLAUDE.md` under ~150–200 lines;
  push detail into path-scoped rules or `notes/` instead.
- **Do not paste secrets** into any output, log, or note. Reference secret names only.

> Source-conflict rulings (the corpus disagreed with itself; these are the B&D calls,
> marked as assumptions): compact/clear threshold is **~30–40%** context (the stricter
> figure) · effort level is **matched to task complexity**, not "max for everything" ·
> reviewers read **the actual deliverable over long plan files** when time-boxed.
