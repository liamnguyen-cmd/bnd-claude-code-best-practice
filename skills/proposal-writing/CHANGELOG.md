# Changelog — proposal-writing

## v0.1.2 — 2026-07-27 (testing; full type coverage)

- Supervised runs on the remaining two types, both on real issued estimates via
  the same read-only harness:
  - **#18 residential** (Parraweena Rd Miranda): total $4,376,142.51 incl GST +
    HBCF reconciled to the cent; total present in all 3 required places; 8 trade
    rows (5 scope + PS + Contingency + Margin); HBCF as the GST-free disbursement
    line; zero stray placeholders; client/address filled; 6 review flags.
  - **#22 remedial** (BD-652 Dulwich Hill): total $1,029,055.58 incl GST + HBCF
    reconciled to the cent; 6 WP rows (4 scope + CONT + MGN); Builder Margin one
    row (20% true-margin); contingency_pct neutralised; HBCF disbursement
    $61,856.23 carried; sample job fully replaced; 8 review flags.
- Line-sum pre-checks: #18's 11 prod lines = subtotal $3,200,101.57 exact;
  #22's 4 WPs = subtotal $679,992.26 exact.
- All three tender types now exercised on real data. Remaining to `live`:
  Director review of the three outputs + one endpoint-path run (Director
  credentials) proving the production render path.

## v0.1.1 — 2026-07-27 (testing)

- First supervised run on a real issued estimate: commercial #23 (L'Mour Dayspa
  fit-out). Real prod rows (read-only pull) fed through the governed fill via the
  CI fake-cx harness — identical code path to the endpoint. Results: total
  $164,849.52 reconciled to the cent; trade rows = works ex-GST $149,863.20
  exactly; Option A percentages neutralised; 29 breakup lines from the estimate's
  own lines; zero HBCF in pricing (the one HBCF string is the Section 8 insurance
  credential, per the real sample); sample job fully replaced; 9 review flags
  surfaced for Director tailoring. Status draft → testing.
- Known gaps to `live`: Director review of the #23 output; one endpoint-path run
  (Director-credential-gated); residential/remedial types not yet exercised.

## v0.1.0 — 2026-07-27 (draft)

- Initial build, Director-instructed, from real sources only: the Director-supplied
  commercial tender sample (received 2026-07-25) + companion schedule xlsx, the three
  governed `.dc.html` masters and fill-service contract (`tender_fill.py`,
  `data_builder.py`, tender endpoints), and corpus docs N3 v0.2 / N6 v0.2.
- Encodes: the three document spines, per-type money models (remedial margin-inclusive
  WPs / residential contingency-fold / commercial Option A no-HBCF), verbatim standard
  wording blocks, verification gates (cent reconciliation, placeholder sweep, HBCF
  rules, PII check), and the fail-closed + human-send guardrails.
- Status `draft` — not yet exercised on a real issued estimate; promote after a
  supervised run.
