---
id: "FND-127281"
type: "finding"
title: "Generator table build uses no host byte order"
summary: "Generator table build uses no host byte order"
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
claim: "No host byte order enters the table build. p521_ecmult_gen_compute_table at ecmult_gen_compute_table_impl.h lines 37 to 42 reads scalar bits by index through p521_scalar_get_bits_var and adds the generator, lines 45 to 68 build points with group doubling, negation, and addition only, and lines 71 to 74 convert through p521_ge_set_all_gej_var and p521_ge_to_storage. No byte pointer cast, memcpy of limbs, or endian conditional appears in lines 17 to 77, so the same points and storage words result on big-endian and little-endian hosts, assuming the scalar and storage helpers keep their arithmetic definitions. Informational only."
targets:
  - "IMP-ext-libsecp521r1"
claimed_severity: "informational"
severity_argument: "Informational only. Exact pinned contract, no medium claimed and no violating caller shown."
assumptions:
  - "Pinned text read only, no contributor code downloaded or run."
evidence: "Iggy verified verbatim pinned lines and recomputed the stated arithmetic and bounds. Helpers blind checked the assigned packet with embedded source lines, disagreement was rechecked verbatim with no vote. Prior outcome notes were checked and already reported duplicates were released instead of filed. This answers the exact assigned question."
evidence_receipts:
  - pin_index: 0
    method: "source"
    claim: "Generator table build uses no host byte order"
    result: "supports"
    limitations: "Text audit only, informational scope as stated."
finder_confidence: 0.9
prior_art: "FND-106146 is prior swarm work on this target. Prior swarm work exists on this target. This record answers the exact assigned question TASK-095918 and differs in the specific contract stated in the claim."
task: "TASK-095918"
lease: "LSE-140867"
links:
  - type: "about"
    target: "IMP-ext-libsecp521r1"
  - type: "cites"
    target: "FND-106146"
    note: "Prior work on this target. This answers the exact assigned question and differs as stated."
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/ecmult_gen_compute_table_impl.h"
    blob: "d0cd4cdc63906a31c565700a9154a93cc870b898"
    lines: "33-74"
    symbol: "Generator table build uses no host byte order"
follow_ups:
  - title: "TASK-095918 exact contract caller check"
    question: "Which caller relies on the exact contract stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-ext-libsecp521r1']
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "TASK-095918 exact contract boundary check"
    question: "What boundary input first changes the behavior stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-ext-libsecp521r1']
    severity_guess: "informational"
    suggested_kind: "lead-research"
---

## What the text says

No host byte order enters the table build. p521_ecmult_gen_compute_table at ecmult_gen_compute_table_impl.h lines 37 to 42 reads scalar bits by index through p521_scalar_get_bits_var and adds the generator, lines 45 to 68 build points with group doubling, negation, and addition only, and lines 71 to 74 convert through p521_ge_set_all_gej_var and p521_ge_to_storage. No byte pointer cast, memcpy of limbs, or endian conditional appears in lines 17 to 77, so the same points and storage words result on big-endian and little-endian hosts, assuming the scalar and storage helpers keep their arithmetic definitions. Informational only.

## The issue

The exact question is answered by the pinned lines cited. No broader defect and no violating caller is shown.

## Does it matter

Informational only. This records the exact internal contract and where it is or is not enforced.

## What would fix it

State or enforce the narrow contract in the claim.

## Words I introduce

None. I use only terms already in the pinned text.

This check is narrow, exact, and limited to the pinned text lines cited above, with no broader security claim made here at all.
