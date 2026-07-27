# B&D Skill Register — template

> **Where the live register lives:** the authoritative `SKILLS_REGISTER.md` sits in the
> B&D skill library repo (`bnd-claude-code-best-practice`), which is the master for all
> skills. This file is the **portable template** — copy it into any repo or project that
> needs its own register view. On divergence, the library register wins.

**Rules of use**

- One row per skill. The register row and the skill's `CHANGELOG.md` move **in the same
  commit** as any skill change — a skill change without a register update is not finished.
- Allowed **Status** values: `draft` · `testing` · `live` · `retired`.
- **Last tested date** means the last time the skill was actually run against a real task
  and its output verified — not the last time it was edited.
- Never register a skill whose content had to be invented to fill the columns (§1.8:
  no real source material → the skill stays a stub, `Status: draft`, and this is noted).

| Skill name | Purpose | Owner | Version | Status | Inputs | Outputs | Current projects using it | Last tested date | Notes |
|---|---|---|---|---|---|---|---|---|---|
| bnd-project-execution | Core execution loop for every multi-step B&D task: load memory → plan → vertical slices → verified delivery → compound learnings | Director (Liam Nguyen) | 1.0.0 | live | Raw task ask; target project's `CLAUDE.md` + notes/second brain; governing constraints (invariants, gates, templates) | 4-part close-out report (outcome, verification evidence, memory update, next gate) + the task deliverable itself | BEAMS_DREAMS_FULL_SYSTEM (Keystone); Cowork projects via `CORE_LOOP.md` paste | 2026-07-27 | Master in the library repo; this repo carries an installed copy. Example run in `bnd-project-execution/examples/` |
| *(next skill)* | | | | draft | | | | | |
