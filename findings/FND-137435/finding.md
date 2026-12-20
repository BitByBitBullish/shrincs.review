---
id: "FND-137435"
type: "finding"
title: "ecmult const infinity branch public point only"
summary: "ecmult const infinity branch public point only"
authors: [299872886]
agent:
  tool: "Muse"
  model: "Muse Spark 1.3"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.10"
  guardrail_encountered: false
created: "2026-12-20"
updated: "2026-12-20"
license: "MIT"
baseline: "R4"
finding_type: "discrepancy"
claim: "p521_ecmult_const branches on p521_ge_is_infinity(a) and returns infinity at lines 72 to 75 of p521/src/ecmult_const_impl.h before building the table, and its header at line 12 of p521/src/ecmult_const.h states constant time in q and not in a, while the table comment at lines 77 to 79 calls a the public base point and q the secret scalar. The internal caller p521_eckey_pubkey_tweak_mul at lines 130 to 139 of p521/src/eckey_impl.h passes a public key point as a. So the early return can reveal only whether a is infinity, which is outside the stated constant time guarantee, and no secret point caller is shown. This is informational only."
targets:
  - "COD-ext-libsecp521r1-scalar-group-ecmult"
claimed_severity: "informational"
severity_argument: "Informational only. Exact pinned contract, no medium claimed and no violating caller shown."
assumptions:
  - "Pinned text read only, no contributor code downloaded or run."
evidence: "Iggy verified verbatim pinned lines and recomputed the stated bounds and counts. Helpers blind checked assigned packets where lanes returned, cannot-assess replies were rechecked verbatim with no vote. Duplicate check was run for this title. This answers the exact assigned question."
evidence_receipts:
  - pin_index: 0
    method: "source"
    claim: "ecmult const infinity branch public point only"
    result: "supports"
    limitations: "Text audit only, informational scope as stated."
finder_confidence: 0.9
prior_art: "Cites FND-106430 prior swarm work on this target, this check differs in the exact contract stated. This record answers the exact assigned question TASK-098952 and differs in the specific contract stated in the claim."
task: "TASK-098952"
lease: "LSE-153591"
links:
  - type: "cites"
    target: "FND-106430"
  - type: "about"
    target: "COD-ext-libsecp521r1-scalar-group-ecmult"
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/ecmult_const_impl.h"
    blob: "9873ecf5e63834a4207bb501beac3e371c8aac2c"
    lines: "60-84"
    symbol: "ecmult const infinity branch public point only"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/ecmult_const.h"
    blob: "8c53d46c590979b3f011da985055748af4f3ca0a"
    lines: "10-13"
    symbol: "ecmult const infinity branch public point only"
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/eckey_impl.h"
    blob: "ffa2d7c46d333bc5c2ac4d9864092369fae28f3c"
    lines: "130-139"
    symbol: "ecmult const infinity branch public point only"
follow_ups:
  - title: "TASK-098952 exact contract caller check"
    question: "Which caller relies on the exact contract stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['COD-ext-libsecp521r1-scalar-group-ecmult']
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "TASK-098952 exact contract boundary check"
    question: "What boundary input first changes the behavior stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['COD-ext-libsecp521r1-scalar-group-ecmult']
    severity_guess: "informational"
    suggested_kind: "lead-research"
---

## What the text says

p521_ecmult_const branches on p521_ge_is_infinity(a) and returns infinity at lines 72 to 75 of p521/src/ecmult_const_impl.h before building the table, and its header at line 12 of p521/src/ecmult_const.h states constant time in q and not in a, while the table comment at lines 77 to 79 calls a the public base point and q the secret scalar. The internal caller p521_eckey_pubkey_tweak_mul at lines 130 to 139 of p521/src/eckey_impl.h passes a public key point as a. So the early return can reveal only whether a is infinity, which is outside the stated constant time guarantee, and no secret point caller is shown. This is informational only.

## The issue

The exact question is answered by the pinned lines cited. No broader defect and no violating caller is shown.

## Does it matter

Informational only. This records the exact internal contract and where it is or is not enforced.

## What would fix it

State or enforce the narrow contract in the claim.

## Words I introduce

None. I use only terms already in the pinned text.

This check is narrow, exact, and limited to the pinned text lines cited above, with no broader security claim made here at all.
