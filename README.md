# bnd-claude-code-best-practice

Shared Claude Code operating assets for Beams & Dreams.

## Contents

- [`CORE_LOOP.md`](CORE_LOOP.md) — the B&D core operating loop as a paste-ready
  standing instruction for any surface: drop it into a project's `CLAUDE.md`, a
  Cowork project's instructions, or a claude.ai project's custom instructions.
- [`.claude/skills/bnd-project-execution/`](.claude/skills/bnd-project-execution/) —
  the B&D core project execution skill (the standard operating loop for any multi-step
  B&D task), distilled 2026-07-27 from the NotebookLM operating corpus. See its
  [README](.claude/skills/bnd-project-execution/README.md) for what it does, when to
  use it, and its limitations.

## Using a skill from this repo

- Working inside this repo: skills under `.claude/skills/` load automatically.
- In another project: copy the skill folder into that project's `.claude/skills/`,
  or into `~/.claude/skills/` to make it available globally on your machine.

The canonical, governed copy of `bnd-project-execution` lives in the
`BEAMS_DREAMS_FULL_SYSTEM` repository; this repo mirrors it for cross-project reuse.
When the two differ, the `BEAMS_DREAMS_FULL_SYSTEM` copy wins.
