# bnd-claude-code-best-practice

The Beams & Dreams internal skill library and shared Claude Code operating
assets. Treat this as a product library, not a folder of prompts: one subfolder
per skill, each with `SKILL.md`, `README.md`, `CHANGELOG.md`, and optional
`examples/`; every skill tracked in the register.

## Start here

- **[`SKILLS_REGISTER.md`](SKILLS_REGISTER.md)** — the index of every skill:
  what it does, inputs/outputs, version, status, which projects use it.
- **[`CORE_LOOP.md`](CORE_LOOP.md)** — the B&D core operating loop as a
  paste-ready standing instruction for any surface (a project's `CLAUDE.md`,
  Cowork project instructions, claude.ai project instructions).

## Skill library (`skills/`)

- [`skills/bnd-project-execution/`](skills/bnd-project-execution/) — **live
  v1.0.0** — the core operating loop as a triggerable skill.
- [`skills/proposal-writing/`](skills/proposal-writing/) — **testing v0.1.2** —
  B&D tender/proposal drafting (three real document spines, governed money models,
  standard wording, verification gates). Supervised runs passed on real estimates #23, #18 and #22 (all three types)
  (2026-07-27); promotes to live on Director review of that output.
- `skills/estimating-core/` · `skills/outreach-campaigns/` ·
  `skills/content-production/` · `skills/obsidian-second-brain/` — **planned**,
  stub READMEs only; each states its intended scope and what real source material
  it is blocked on. No invented content ships (B&D never-bluff rule).

## Installing a skill into a project

1. Check the register: only `live` (or `testing`, knowingly) skills install.
2. Copy the skill folder into the consuming repo's `.claude/skills/<name>/`
   (or `~/.claude/skills/<name>/` for machine-global use). Claude Code and
   Cowork auto-load it from there.
3. Add the project to the skill's "Current projects using it" row in the
   register.

**This repo is the master for skills.** Installed copies win nothing on
divergence — update here first, then re-copy outward. (The always-on core-loop
*directive* embedded in `BEAMS_DREAMS_FULL_SYSTEM`'s `CLAUDE.md` remains
governed by that repo; `CORE_LOOP.md` here mirrors it.)

## Changing a skill

Same commit/PR must carry: the SKILL.md change + `CHANGELOG.md` version bump +
register row update. Re-test on a real task before flipping status to `live`
and record the date in the register.
