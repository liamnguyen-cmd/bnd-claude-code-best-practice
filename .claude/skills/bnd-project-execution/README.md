# bnd-project-execution

The Beams & Dreams core operating skill: one repeatable execution loop for any
multi-step B&D task, distilled from the NotebookLM operating corpus (19 files,
Drive folder `1mQCmGnNLv1ce9-NvSI9sMFVimcoIzW31`, reviewed 2026-07-27).

## What it does

Turns B&D's operating playbook into a standing procedure Claude follows every time:
load project memory → align and plan (with a stated Definition of Done and GO/NO-GO
for new work) → decompose into vertical slices → delegate noisy research to subagents →
verify every deliverable with a real feedback loop → keep context lean (rewind, don't
argue) → ship small increments → compound learnings back into project memory before
closing out.

## When to use it

Any B&D task that spans more than one step, touches project records, or will be
repeated on future jobs: project delivery, estimating support, proposal drafting,
outreach batches, operational automation, second-brain/Obsidian upkeep. Not needed
for one-off single-step questions.

## Inputs expected

- The raw task ask.
- The target project's `CLAUDE.md` (or equivalent rulebook) and `notes/` / second-brain
  directory if present.
- The project's governing constraints (invariants, gates, templates, rate libraries).
  Missing real sources are a stop condition, not something to invent around.

## Outputs produced

Every completed task reports four things: **outcome**, **verification evidence**,
**memory update** (append-only changelog/learnings entry + any new standing rule),
and the **next human gate**. Deliverables themselves vary by task (documents,
analyses, code, records).

## Project types it applies to

All current and future B&D projects — Keystone (estimating platform), remedial and
residential construction jobs, proposal/tender work, outreach and content operations,
and internal tooling. It is deliberately project-agnostic: project-specific rules stay
in each project's own `CLAUDE.md`, which this skill defers to and never overrides.

## Limitations & boundaries

- **It is a process skill, not a domain skill.** It contains no rates, prices, clauses,
  or building-code knowledge; those live in each project's governed sources.
- **Human gates stand.** It never authorizes approving, issuing, paying, or sending —
  those remain human actions under each project's invariants.
- **Source boundaries:** built strictly from the NotebookLM corpus. The corpus's
  generic manuals contained no B&D-specific content; the B&D mapping comes from the
  eight `bnd-*` draft skill files in the same folder. Three source artifacts were
  excluded as leakage from unrelated notebooks: an `Asia/Karachi` timezone rule,
  presentation-deck badge/renumbering rules, and HSL design-token values.
- **Marked assumptions:** where sources conflicted, the stricter/safer reading was
  chosen and flagged in the SKILL.md footer (context threshold ~30–40%; effort matched
  to task; deliverable-first review).

## Skill split plan (from the source review)

The corpus supports up to four skills, in priority order:

1. **bnd-project-execution** (this skill) — the core loop; strongest and most repeated
   signal across all 19 files. Built now.
2. **bnd-proposal-outreach** — proposal/tender drafting and outreach fan-out. Sources
   mention it repeatedly but give thin specific guidance; worth building once real
   proposal/outreach playbook material is added to the corpus.
3. **bnd-second-brain** — Obsidian/notes structuring (folder taxonomy, heading
   hierarchy, relative links, diary entries). Moderate support; its mandatory parts
   (append-only logs, compounding rules) are already folded into step 9 of the core
   skill, so a separate skill is optional.
4. **bnd-content** — weakest source support; not recommended until real content
   examples exist.
