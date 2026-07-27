# proposal-writing

**Status: testing (v0.1.2, 2026-07-27)** — supervised runs completed on all three
types against real issued estimates (#23 commercial, #18 residential, #22
remedial): every total reconciled to the engine to the cent, all per-type gates
passed. Flips to `live` after the Director reviews the three outputs plus one
endpoint-path run (see `CHANGELOG.md` for run records).

The B&D tender/proposal drafting skill: the three real document structures
(residential 18-sheet, remedial 14-sheet, commercial 11-section), the governed money
model per job type, the standard wording blocks (validity, basis of pricing, PS/PC
adjustment, the commercial exclusions list), and the verification gates that decide
whether a document may leave the building.

## What it does

Drives tender production the governed way: verify the issued estimate → generate via
the fill service (never hand-build pricing) → tailor the narrative slots from the
review flags → apply standard wording verbatim → verify (cent-level reconciliation,
no surviving placeholders, HBCF rules per type, PII check) → hand to the Director
with reconciliation + flags. Drafting ends at a staged document or Gmail draft;
sending is always human.

## When to use it

Any production, tailoring, or pre-issue review of a B&D tender or proposal —
"draft the tender for estimate N", "tailor this cover letter", "review before it
goes out", "what goes in a commercial tender".

## Inputs / outputs

**In:** issued estimate ID, job type, per-project facts for the narrative slots
(missing facts become flagged slots, never inventions).
**Out:** the filled document (or the fail-closed reason), cent-level reconciliation,
review-flag list, PII/consistency findings, next Director gate.

## Sources (all real, extracted 2026-07-27)

- Director-supplied commercial tender sample (Drive `1LVSibIub…` + schedule xlsx) —
  structure, standard wording, exclusions/terms.
- The governed masters + fill service (`backend/app/tender_templates/` in
  `BEAMS_DREAMS_FULL_SYSTEM`): section spines, placeholder inventories, money models,
  guard list.
- Corpus docs N3 (Commercial & Contract Templates v0.2) and N6 (Worked Examples v0.2).

## Limitations & boundaries

- **Process + structure skill.** It holds no rates and prices nothing; figures come
  from the governed engine via the fill service.
- **Keystone-coupled for generation:** the generate step assumes the Keystone tender
  endpoints. For a proposal outside Keystone, steps 3–6 (tailoring, wording,
  verification, gates) still apply; step 2 does not — pricing must still come from a
  governed source, never be composed by hand.
- **Send is out of scope, permanently.** Also does not cover outreach campaigns
  (separate planned skill) or payment-claim advisories.
- The commercial sample contains client PII on its experience pages — reuse of any
  case-study content in a new tender requires the Director's approval per client.
