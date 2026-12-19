---
id: "FND-126064"
type: "finding"
title: "Gen blind initializes SHAKE256 before absorbing"
summary: "Gen blind initializes SHAKE256 before absorbing"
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
claim: "p521_shake256_write at shake256_impl.h lines 82 to 93 only checks that the state is not finalized, so it does not itself guarantee fresh initialization. The gen_blind caller does guarantee it: ecmult_gen_impl.h line 141 calls p521_shake256_initialize before the tag, keydata, and seed32 writes at lines 142 to 144. The v4 path also initializes inside p521_shake256_v4_init at shake256_impl.h line 135 before any frame writes. Informational only."
targets:
  - "IMP-ext-libsecp521r1"
claimed_severity: "informational"
severity_argument: "Informational only. Exact pinned contract, no medium claimed and no violating caller shown."
assumptions:
  - "Pinned text read only, no contributor code downloaded or run."
evidence: "Iggy verified verbatim pinned lines and recomputed the stated arithmetic and bounds. Helpers blind checked the assigned packet with embedded source lines, disagreement was rechecked verbatim with no vote. Duplicate check returned false. This answers the exact assigned question."
evidence_receipts:
  - pin_index: 0
    method: "source"
    claim: "Gen blind initializes SHAKE256 before absorbing"
    result: "supports"
    limitations: "Text audit only, informational scope as stated."
finder_confidence: 0.9
prior_art: "GRV-075379 is prior swarm work on this target. This record answers the exact assigned question TASK-086787 and differs in the specific contract stated in the claim."
task: "TASK-086787"
lease: "LSE-139644"
links:
  - type: "about"
    target: "IMP-ext-libsecp521r1"
  - type: "cites"
    target: "GRV-075379"
    note: "Prior work on this target. This answers the exact assigned question and differs as stated."
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/ecmult_gen_impl.h"
    blob: "4aff7f1cfacda0895129a00726ce293943824a68"
    lines: "136-147"
    symbol: "Gen blind initializes SHAKE256 before absorbing"
follow_ups:
  - title: "TASK-086787 exact contract caller check"
    question: "Which caller relies on the exact contract stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-ext-libsecp521r1']
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "TASK-086787 exact contract boundary check"
    question: "What boundary input first changes the behavior stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-ext-libsecp521r1']
    severity_guess: "informational"
    suggested_kind: "lead-research"
---

## What the text says

p521_shake256_write at shake256_impl.h lines 82 to 93 only checks that the state is not finalized, so it does not itself guarantee fresh initialization. The gen_blind caller does guarantee it: ecmult_gen_impl.h line 141 calls p521_shake256_initialize before the tag, keydata, and seed32 writes at lines 142 to 144. The v4 path also initializes inside p521_shake256_v4_init at shake256_impl.h line 135 before any frame writes. Informational only.

## The issue

The exact question is answered by the pinned lines cited. No broader defect and no violating caller is shown.

## Does it matter

Informational only. This records the exact internal contract and where it is or is not enforced.

## What would fix it

State or enforce the narrow contract in the claim.

## Words I introduce

None. I use only terms already in the pinned text.

This check is narrow, exact, and limited to the pinned text lines cited above, with no broader security claim made here at all.
