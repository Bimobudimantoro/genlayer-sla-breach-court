# SLA Breach Court

A GenLayer Intelligent Contract that adjudicates service-level agreement
disputes. A provider registers an SLA on-chain. A customer files a breach
claim for one incident with public evidence. GenLayer validators fetch the
evidence, answer three checks under equivalence-principle consensus, and the
contract derives the verdict deterministically from the check pattern. Service
credits are recorded on-chain for the customer when a breach is proven.

Contract (Studio, chain 61999):
`0x26341a5fe32825B8F029CD0F5338E8Fa249222a1`
Explorer: https://explorer-studio.genlayer.com/address/0x26341a5fe32825B8F029CD0F5338E8Fa249222a1

## Why this needs GenLayer

An SLA dispute is judgment over natural language and web evidence: was the
service actually down in the claimed window, did the downtime reach the
threshold written in the agreement, and does an exclusion clause cover the
cause the evidence states. No deterministic oracle answers that. A single
operator answering it is exactly the conflict of interest the customer is
disputing. Validators reading the same evidence and agreeing on the same
three-boolean check pattern is the adjudication layer doing its one job.

## Flow

```
provider                     customer                    validators
   |                            |                            |
   |-- register_sla ----------> |                            |
   |   service, uptime_bps,     |                            |
   |   threshold_minutes,       |                            |
   |   exclusions, status_url   |                            |
   |                            |-- file_claim ------------> |
   |                            |   incident_id, window,     |
   |                            |   claimed minutes,         |
   |                            |   evidence_url (https)     |
   |                            |-- settle_claim ----------> |
   |                            |              fetch evidence|
   |                            |              3 checks:     |
   |                            |              service_down? |
   |                            |              exceeds?      |
   |                            |              exclusion?    |
   |<----------- verdict derived deterministically ----------|
   |   BREACH / NO_BREACH / UNDECIDED, credits recorded      |
```

## Verdict rules

The verdict is never a free-form model label. Validators answer booleans,
the contract derives the outcome:

| sufficient | service_down | exceeds_threshold | exclusion_applies | verdict | credits |
|---|---|---|---|---|---|
| false | any | any | any | UNDECIDED | 0 |
| true | true | true | false | BREACH | 100 |
| true | otherwise | | | NO_BREACH | 0 |

Equivalence principle: validators must agree on all four booleans
(`sufficient`, `service_down`, `exceeds_threshold`, `exclusion_applies`).
Notes and summary wording may differ.

## Methods

Write:

- `register_sla(service_name, uptime_bps, threshold_minutes, exclusions, status_url) -> sla_id`
  Uptime promise in basis points, 9000 to 10000. Threshold 1 to 10080
  minutes. Exclusions text is the only text that can excuse downtime.
- `deactivate_sla(sla_id)` Provider only. Existing claims stay settleable.
- `file_claim(sla_id, incident_id, window_desc, claimed_downtime_minutes, evidence_url) -> claim_id`
  Customer must differ from provider. One claim per incident id per SLA.
  SLA must be active. Evidence must be an https URL.
- `settle_claim(claim_id) -> verdict` Customer or provider, exactly once,
  only while the claim is OPEN.

View:

- `get_sla(sla_id)`, `get_claim(claim_id)` Full stored state as JSON,
  including the complete checks result.
- `credits_for(address)` Total service credits recorded for a customer.
- `total_slas()`, `total_claims()`

## No silent clipping

Every text field is length-validated and rejected when overlong. Nothing is
truncated before storage. Validator notes over 200 characters and summaries
over 300 are replaced with an explicit omission marker, never cut mid-text,
and they never influence the verdict. The one prompt bound is disclosed:
validators see at most the first 6,000 characters of the evidence page and
are instructed to answer insufficient instead of guessing when the deciding
fact is not visible.

## Live test, 27 Dec 2026

Deployed on Studio 61999, deploy tx
`0x40f2a589902d1907ccae60a0197b5498cb167a525016e5790ab8e2e880623e6f`.
State read back after every transaction. Final state: 3 SLAs, 4 claims.

Evidence honesty note: the test SLAs are labelled test SLAs. The evidence
page is a public post-mortem index
(raw.githubusercontent.com/danluu/post-mortems) standing in for a status
page. It states in plain text that several Cloudflare services became
unavailable for 121 minutes on 24 January 2023 due to an error releasing
code that manages service tokens. The claims are grounded in that text.

1. BREACH path. SLA 1: threshold 60 minutes, exclusions limited to
   customer-side network failure and force majeure. Claim 2: incident
   24 January 2023, claimed 121 minutes. Settle tx
   `0xf2028962aec72f2e9eb5625bd09103d19967c45d029d6b7f44f817c74c81ba45`.
   Readback: SETTLED, verdict BREACH, checks sufficient true, service_down
   true, exceeds_threshold true, exclusion_applies false, credits_awarded
   100, `credits_for(customer)` = 100.
2. NO_BREACH path. SLA 2: same service, threshold 180 minutes. Claim 3:
   same incident, same evidence, claimed 121 minutes. Settle tx
   `0xf6d1b5fb051a4ba0b1485c6679d491896433bfa456ef4d46691385a2f043e23e`.
   Readback: SETTLED, verdict NO_BREACH, exceeds_threshold false with note
   that 121 minutes is below the 180-minute threshold, credits 0, customer
   credit balance unchanged at 100.
3. UNDECIDED path. SLA 0 and claims 0 and 1 used a Wikipedia evidence URL
   the validators could not fetch. Both settled UNDECIDED with reason
   "Evidence page could not be fetched.", sufficient false, credits 0. The
   failure is recorded honestly instead of guessed.
4. Guards, each reverted with state unchanged on readback: provider
   claiming against their own SLA, duplicate incident id on the same SLA,
   settling an already settled claim, customer deactivating the provider's
   SLA, filing a claim on a deactivated SLA. Provider deactivation itself
   succeeded and read back `active: false`.

## Honest scope

- Credits are points recorded in the contract, not tokens and not money.
  Paying them out is the provider's off-chain or follow-up contract job.
- Validators judge the evidence page as fetched at settle time. A status
  page that changes after the incident can change the outcome; pinning
  evidence snapshots is future work.
- The 6,000-character evidence prompt bound means the deciding fact must be
  visible early on the page, or the claim settles UNDECIDED by design.
- One claim per incident id prevents duplicate claims for the same incident
  on one SLA, but two different incident ids for the same real outage are
  a governance problem this primitive does not solve.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).
