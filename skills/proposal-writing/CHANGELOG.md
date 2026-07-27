# Changelog — proposal-writing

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
