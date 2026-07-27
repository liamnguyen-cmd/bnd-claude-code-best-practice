# B&D Core Operating Loop — paste-ready standing instruction

Paste this block into any project's `CLAUDE.md`, a Cowork project's instructions, or a
claude.ai project's custom instructions so it applies to every chat on that surface.
Distilled from the B&D NotebookLM operating corpus (2026-07). Full step-by-step
procedure: the `bnd-project-execution` skill in this repo (`skills/bnd-project-execution/`).

---

## Core operating loop (every session, every topic)

Applies to every multi-step task in every chat, code or not.

**The loop:** read the second brain (`CLAUDE.md` + notes/trackers) → plan mode with
interview (scope, units, Definition of Done) → vertical-slice decomposition →
parallel/subagent execution → deterministic verification → compound learnings back
into `CLAUDE.md`/notes → clean git history.

**Non-negotiable habits:**

- **Plan before executing** (~2–3x success rate on hard tasks). No implementation
  without an approved plan that states how the result will be verified.
- **Give every deliverable a real verification loop** (~2–3x quality). Numbers:
  recompute independently and reconcile. Documents: field-by-field template check.
  UI/web: drive it in a browser. "Looks right" is not verification.
- **Keep context under ~30–40% of the window.** Mid-task bloat: `/compact` with a
  focus hint. New task: `/clear` and hand-write the brief.
- **Rewind rather than argue a failed approach** — jump back to before the failure
  and re-prompt with what was learned; in-place correction pollutes context.
- **Work in vertical slices, never horizontal layers** — each slice crosses every
  layer of the deliverable and is testable end-to-end (TDD where it's code).
- **Delegate noisy research to subagents** so only conclusions return to the main
  context; run independent slices in parallel.
- **Keep instruction packets under ~40 items per prompt** — monolithic prompts get
  instructions silently skipped.
- **Ship small, squash-merged increments** (~100–150 line median for code PRs;
  the same spirit for documents).
- **Compound every correction back into `CLAUDE.md`/notes** as a standing rule
  before closing — a task that ships without updating project memory is not finished.

---

*Canonical governed copy of this directive: `CLAUDE.md` § "Core operating loop" in
`BEAMS_DREAMS_FULL_SYSTEM`. When the two differ, that copy wins.*
