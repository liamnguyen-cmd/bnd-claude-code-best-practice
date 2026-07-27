---
name: proposal-writing
description: >
  The Beams & Dreams tender/proposal drafting playbook. Use whenever a B&D tender or
  proposal is being produced, tailored, or reviewed — residential, remedial, or
  commercial — including "draft the tender for estimate N", "tailor the cover letter",
  "check this proposal before it goes out", or "what goes in a commercial tender".
  Encodes the real B&D document structures, the governed money model per job type, the
  standard wording blocks, and the verification gates. Apply it even when the user just
  says "proposal", "tender", "quote document", or "submission".
when_to_use: Any production, tailoring, or pre-issue review of a B&D tender/proposal document.
---

# B&D Proposal Writing — tender production the governed way

Built from real sources only (2026-07-27): the Director-supplied commercial tender
sample, the three governed `.dc.html` masters, the fill-service data contract, and
corpus docs N3/N6. The one idea underneath everything: **the document is presentation;
the engine is truth.** Every figure comes from the issued estimate; the writing work is
structure, tailoring, and wording — never pricing.

## Required inputs

1. The **issued** estimate ID (only issued estimates produce tenders; drafts refuse).
2. The job type — residential, remedial, or commercial — it routes everything.
3. Per-project facts for the narrative slots (recipient, consultants/documentation,
   programme, commercial metrics). If a fact isn't supplied or in a real project
   document, leave the slot flagged for the Director — never invent it.

## The three document structures (real spines — follow, don't improvise)

- **Residential** (18 sheets): Cover → Contents → Cover letter → Trade summary →
  Scope basis → Submission details → Contractor details → About us → Core services →
  Our team → Experience ×6 → Accreditations → Customer acceptance.
- **Remedial** (14 sheets): Cover → Contents → Cover letter → Pricing schedule (WP
  table) → PC & provisional sums → Option items → Schedule of rates → Inclusions,
  omissions & notes → Programme, timing & validity → Contractor details & insurances →
  Management team → Experience ×2 → Signatures & acceptance.
- **Commercial** (11 sections): Cover → Contents → Cover letter → Executive summary &
  basis of tender (development description, GFA/period/$-per-m² KPIs, documentation
  priced, basis of estimation) → Trade summary → Detailed trade breakup → PS & PC
  schedule → Inclusions, exclusions & conditions → Programme & submission → Company
  details, insurances & accreditations → Project team → Project experience →
  Signatures & acceptance.

## The money model per type (governed — never re-derive)

| Type | Presentation | HBCF |
|---|---|---|
| Remedial | WP lump sums (margin-inclusive sell), Builder Margin row "applied on the total, not per line" | Separate GST-free disbursement row |
| Residential | Trade rows at cost (contingency folded), margin its own row, totals ladder ends "Incl GST, Margin & HBCF" | Separate GST-free line |
| Commercial (Option A) | Trades at cost; **Overheads & Margin** and **Contingency** as their own governed dollar rows; template %-arithmetic neutralised | **None** — fill fails closed if the estimate carries HBCF |

## Steps

1. **Verify the estimate first.** Confirm it exists, is `issued`, and note its job
   type and governed totals (subtotal, margin, contingency, GST, grand total, HBCF).
   Read the figures — never compute them.
2. **Generate through the governed path.** The document is produced by the fill
   service (`POST /estimates/{id}/tender`, or `/tender-pdf` for the self-contained
   PDF) — Director-only, issued-only. Never hand-assemble a tender's pricing tables:
   the fill reconciles every row to the engine to the cent and refuses otherwise.
3. **Tailor the narrative slots** — this is the real writing work, driven by the
   fill's `review_flags`: recipient block (name/role/organisation), scope line /
   development description, commercial executive metrics (GFA, construction period —
   from real project documents only), the "documentation priced" list (actual
   consultants, drawing sets, BoQ reference and dates), programme durations, and
   which experience projects best match this client.
4. **Use the standard wording blocks, don't rewrite them** (N3 §4–5 holds the
   verbatim text): 60-day firm validity · "priced strictly against the tender
   documentation listed; design development beyond that set is a variation" ·
   drawings-over-BoQ conflict rule · PS/PC "adjusted to actual on substantiation at
   final account; unspent allowance credited in full" · monthly progress claims ·
   working hours and weather-EOT wording · the standard commercial EXCLUDED list
   (authority fees, consultant fees, latent conditions, escalation, EBA extra-overs,
   unshown works). Adjust per job only by adding job-specific items, not by softening
   the standards.
5. **Verify before it goes anywhere** — the document ships only when:
   - every total ties to the engine to the cent, and the tender sum reads identically
     in all places it appears (cover letter, pricing section, acceptance page — a
     mismatch like stale letter figures is a known real failure mode);
   - no unfilled placeholder (`[...]`, EXAMPLE data) survives anywhere;
   - commercial: no HBCF reference exists; residential/remedial: HBCF appears as the
     separate GST-free disbursement only;
   - experience/case-study pages carry no other client's personal details that
     haven't been approved for reuse (PII check).
6. **Report and hand to the Director.** Deliver the document plus: the reconciliation
   result, the review-flag list (what was tailored, what still needs their input),
   and any PII findings. Issue and send are theirs: at most stage a Gmail **draft**
   via the governed endpoint — never send.

## Output format

1. The filled tender document (or the fail-closed reason, verbatim).
2. Reconciliation: engine totals vs document totals, stated to the cent.
3. Review flags: each slot tailored, each still needing Director input.
4. PII/consistency findings, if any.
5. Next gate: Director review → Director sends.

## Guardrails — do not

- **Never price, re-price, or re-derive.** No figure is ever computed from the
  templates' native % ladders (the commercial sample's 6%/3% arithmetic is
  presentation, not the governed model). The engine's stored figures are the only
  source.
- **Never work around a refusal.** A fail-closed response (`TenderDataError`,
  `rendered:false`, HBCF-on-commercial, non-issued estimate) means something upstream
  is wrong — surface it; do not hand-edit a document into existence.
- **Never invent** consultants, metrics, scope items, programme dates, or experience
  projects. Missing fact → flagged slot for the Director.
- **Never treat exemplars as rate sources.** Issued tenders (N6) inform structure and
  wording only; their numbers are historical.
- **Never add a per-line markup column** or any margin presentation other than the
  governed one for that job type.
- **Never send.** Drafting ends at a staged document or Gmail draft; a human presses
  send, always.
