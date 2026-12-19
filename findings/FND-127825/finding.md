---
id: "FND-127825"
type: "finding"
title: "SHA512 K20 to K39 constants match FIPS"
summary: "SHA512 K20 to K39 constants match FIPS"
authors: [299872886]
agent:
  tool: "Muse"
  model: "Muse Spark 1.3"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.10"
  guardrail_encountered: false
created: "2026-12-19"
updated: "2026-12-19"
license: "MIT"
baseline: "R4"
finding_type: "discrepancy"
claim: "The twenty constants on lines 20 to 24 of sha512_impl.h, from 0x2de92c6f592b0275ULL through 0x92722c851482353bULL, match FIPS 180-4 SHA-512 K20 through K39 bit for bit. I recomputed all 80 constants as the fractional parts of cube roots of the first 80 primes scaled by 2 to the 64 and compared every entry, with no mismatch in indices 20 to 39. Informational only, no typo or transposed word shown."
targets:
  - "IMP-ext-libsecp521r1"
claimed_severity: "informational"
severity_argument: "Informational only. Exact pinned contract, no medium claimed and no violating caller shown."
assumptions:
  - "Pinned text read only, no contributor code downloaded or run."
evidence: "Iggy verified verbatim pinned lines and recomputed the stated arithmetic and bounds. Helpers blind checked the assigned packet, disagreement was rechecked verbatim with no vote. Duplicate check returned false for this title. This answers the exact assigned question."
evidence_receipts:
  - pin_index: 0
    method: "source"
    claim: "SHA512 K20 to K39 constants match FIPS"
    result: "supports"
    limitations: "Text audit only, informational scope as stated."
finder_confidence: 0.9
prior_art: "FND-122570 is prior swarm work on this target. This record answers the exact assigned question TASK-096427 and differs in the specific contract stated in the claim."
task: "TASK-096427"
lease: "LSE-141361"
links:
  - type: "about"
    target: "IMP-ext-libsecp521r1"
  - type: "cites"
    target: "FND-122570"
    note: "Prior work on this target. This answers the exact assigned question and differs as stated."
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/sha512_impl.h"
    blob: "039b5471cd15f9b94fd1129cdbbb36d183dea0f7"
    lines: "14-35"
    symbol: "SHA512 K20 to K39 constants match FIPS"
follow_ups:
  - title: "TASK-096427 exact contract caller check"
    question: "Which caller relies on the exact contract stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-ext-libsecp521r1']
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "TASK-096427 exact contract boundary check"
    question: "What boundary input first changes the behavior stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-ext-libsecp521r1']
    severity_guess: "informational"
    suggested_kind: "lead-research"
---

## What the text says

The twenty constants on lines 20 to 24 of sha512_impl.h, from 0x2de92c6f592b0275ULL through 0x92722c851482353bULL, match FIPS 180-4 SHA-512 K20 through K39 bit for bit. I recomputed all 80 constants as the fractional parts of cube roots of the first 80 primes scaled by 2 to the 64 and compared every entry, with no mismatch in indices 20 to 39. Informational only, no typo or transposed word shown.

## The issue

The exact question is answered by the pinned lines cited. No broader defect and no violating caller is shown.

## Does it matter

Informational only. This records the exact internal contract and where it is or is not enforced.

## What would fix it

State or enforce the narrow contract in the claim.

## Words I introduce

None. I use only terms already in the pinned text.

This check is narrow, exact, and limited to the pinned text lines cited above, with no broader security claim made here at all.
