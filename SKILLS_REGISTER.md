# B&D Skill Register

The single index of every B&D Claude Skill. **Update this register in the same
commit as any skill change** — a skill change without a register update is not
finished. Statuses: `draft` → `testing` → `live` → `retired`. Planned skills
(no SKILL.md yet) are listed as `planned`.

Owner of all skills unless noted: Liam Nguyen (Director).

## Live

### bnd-project-execution
| Field | Value |
|---|---|
| Folder path | `skills/bnd-project-execution/` |
| What it does | The B&D core operating loop: plan-first → vertical slices → subagent delegation → deterministic verification → context hygiene → small clean increments → compound learnings into project memory |
| When to use | Every multi-step B&D task, any project, code or not (auto-triggers where installed) |
| Inputs required | The raw task ask; the project's `CLAUDE.md` + `notes/`; the project's governing constraints (invariants, gates, templates) |
| Outputs produced | Task deliverable + 4-part report: outcome, verification evidence, memory update, next human gate |
| Current projects using it | `BEAMS_DREAMS_FULL_SYSTEM` (installed at `.claude/skills/`, live on master since PR #229 + always-on `CLAUDE.md` directive since PR #231); any Cowork/claude.ai project where `CORE_LOOP.md` is pasted |
| Last tested date | 2026-07-27 (triggered live in the authoring session; description-level trigger only — no eval suite yet) |
| Version | v1.0.1 (2026-07-27) — see `skills/bnd-project-execution/CHANGELOG.md` |
| Notes / known issues | Companion standing directive: `CORE_LOOP.md`. Sources conflicted on context threshold / effort level — stricter reading chosen, marked as assumptions in SKILL.md footer. Worked example: `examples/example-run.md` (real 2026-07-25 commercial tender session, estimate #23). Portable register template for consuming repos: root `SKILLS_REGISTER_TEMPLATE.md`. |

## Testing

### proposal-writing
| Field | Value |
|---|---|
| Folder path | `skills/proposal-writing/` |
| What it does | B&D tender/proposal drafting: the three real document spines (residential/remedial/commercial), governed money model per type, verbatim standard wording blocks, verification gates (cent reconciliation, placeholder sweep, HBCF rules, PII check), fail-closed + human-send guardrails |
| When to use | Any production, tailoring, or pre-issue review of a B&D tender/proposal |
| Inputs required | Issued estimate ID; job type; per-project facts for narrative slots (missing facts → flagged, never invented) |
| Outputs produced | Filled document (or fail-closed reason) + cent-level reconciliation + review-flag list + PII findings + next Director gate |
| Current projects using it | None yet — not installed anywhere until `live` |
| Last tested date | 2026-07-27 — supervised runs on ALL THREE types, real issued estimates, read-only harness over the governed fill: **#23 commercial** $164,849.52 · **#18 residential** $4,376,142.51 incl GST+HBCF · **#22 remedial** $1,029,055.58 incl GST+HBCF — every total reconciled to the engine to the cent, all per-type gates passed (Option A / 3-place total + HBCF disbursement / one-row true-margin), 23 review flags surfaced across the three. Render endpoint itself not exercised (Director-credential-gated); sandbox Chromium render fails closed — investigated to root cause: the design engine never boots in this container (blank 1-page shell even at 90s virtual budget; junk output destroyed, never delivered). Production render paths (RENDER_TENDER.bat, verified 2026-07-26 / Render endpoint once Chromium installed) are the real-PDF route. `.dc.html` artifacts delivered per production fallback. |
| Version | v0.1.2 (2026-07-27) — see `skills/proposal-writing/CHANGELOG.md` |
| Notes / known issues | Built 2026-07-27 from the Director-supplied commercial sample + governed masters/fill-service + N3 v0.2/N6 v0.2. Generation step is Keystone-coupled (tender endpoints). Full type coverage achieved. Promote to `live` after the Director reviews the three outputs + one endpoint-path run with Director credentials (proves the production premium-PDF path). |

## Planned (no SKILL.md — do not install)

| Skill | Folder path | Intended purpose | Blocked on | Notes |
|---|---|---|---|---|
| estimating-core | `skills/estimating-core/` | Estimating domain rules of engagement (governed engine, true margin, overrides) | Scope decision vs. Keystone `CLAUDE.md` §1 + `estimate-reviewer` agent (must not duplicate/drift) | — |
| outreach-campaigns | `skills/outreach-campaigns/` | High-volume outreach fan-out with human-gated sending | Real outreach material (briefs, sent examples) | Split plan item 2 (other half; proposal-writing built 2026-07-27) |
| content-production | `skills/content-production/` | Brand-voice content with approval gates | Any real content examples | Weakest source support (split plan item 4) |
| obsidian-second-brain | `skills/obsidian-second-brain/` | Vault taxonomy, heading hierarchy, relative links, diary entries | Decision whether vault conventions warrant a skill | Mandatory parts already live in `bnd-project-execution` step 9 (split plan item 3) |

## Register maintenance rules

1. One row/section per skill; new skill = new folder **and** new register entry
   in the same PR.
2. Any SKILL.md change bumps the skill's `CHANGELOG.md` version and the
   register's Version + Last tested date.
3. `Last tested date` means the skill was actually exercised on a real task —
   not just edited.
4. Retired skills keep their folder and register entry (status `retired`,
   with the reason) — never delete history.
5. This library repo is the **master** for skills. Consuming repos install
   copies under their own `.claude/skills/`; on divergence, the library wins.
   List every installing project in "Current projects using it".
