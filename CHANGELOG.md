# Changelog

## v1, 27 Dec 2026

First version, code v0.1.0 in `sla_breach_court.py`.

- `register_sla`, `deactivate_sla`, `file_claim`, `settle_claim`, plus
  `get_sla`, `get_claim`, `credits_for`, `total_slas`, `total_claims`.
- Validators answer three checks (service_down, exceeds_threshold,
  exclusion_applies) plus a sufficient flag under `prompt_comparative`
  equivalence on the four-boolean pattern. Verdict derived deterministically:
  BREACH (100 credits), NO_BREACH (0), UNDECIDED (0, evidence unreachable or
  insufficient or output unparsable).
- Guards: provider cannot claim own SLA, one claim per incident id per SLA,
  claims only on active SLAs, deactivate by provider only, settle exactly
  once by customer or provider.
- No silent clipping: all text fields bound-rejected when overlong, overlong
  validator notes and summaries replaced with explicit omission markers,
  evidence prompt bound of 6,000 characters disclosed to validators and in
  the README.
- Deployed Studio 61999 at
  `0x26341a5fe32825B8F029CD0F5338E8Fa249222a1`, deploy tx
  `0x40f2a589902d1907ccae60a0197b5498cb167a525016e5790ab8e2e880623e6f`.
- Live test 27 Dec 2026, state read back after every tx, final 3 SLAs and
  4 claims: claim 2 BREACH with 100 credits (121-minute Cloudflare incident
  against a 60-minute threshold, settle tx
  `0xf2028962aec72f2e9eb5625bd09103d19967c45d029d6b7f44f817c74c81ba45`),
  claim 3 NO_BREACH on the same evidence against a 180-minute threshold
  (settle tx
  `0xf6d1b5fb051a4ba0b1485c6679d491896433bfa456ef4d46691385a2f043e23e`),
  claims 0 and 1 UNDECIDED because the Wikipedia evidence URL could not be
  fetched by validators, five guard reverts verified by readback.
- Known limitation: credits are recorded points, not a payout. Evidence is
  judged as fetched at settle time, with no snapshot pinning.
