---
id: "FND-126794"
type: "finding"
title: "Split generator halves stay below the half width bound for valid scalars"
summary: "Split generator halves stay below the half width bound for valid scalars"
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
claim: "p521_scalar_split_g at scalar_impl.h lines 589 to 612 copies low words into w0 and masks word 4 with 0x1f, so w0 is always below 2^261 regardless of input. It forms w1 by shifting the input right by 261 bits at lines 601 to 607, so for a valid scalar below 2^521, w1 is below 2^260. The generator only path at ecmult_impl.h lines 218 to 226 passes ng into split_g and then into half length wNAF buffers. A malformed ng with bits at or above 2^521 stored in word 8 would break the w1 bound, and the scalar invariant is only checked by P521_SCALAR_VERIFY at line 592 in verify builds. No malformed caller is shown. Informational only."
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
    claim: "Split generator halves stay below the half width bound for valid scalars"
    result: "supports"
    limitations: "Text audit only, informational scope as stated."
finder_confidence: 0.9
prior_art: "FND-106146 is prior swarm work on this target. This record answers the exact assigned question TASK-089332 and differs in the specific contract stated in the claim."
task: "TASK-089332"
lease: "LSE-140378"
links:
  - type: "about"
    target: "IMP-ext-libsecp521r1"
  - type: "cites"
    target: "FND-106146"
    note: "Prior work on this target. This answers the exact assigned question and differs as stated."
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/scalar_impl.h"
    blob: "8278df4baf268279963cdadd4825db7f699ccb2d"
    lines: "589-612"
    symbol: "Split generator halves stay below the half width bound for valid scalars"
follow_ups:
  - title: "TASK-089332 exact contract caller check"
    question: "Which caller relies on the exact contract stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-ext-libsecp521r1']
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "TASK-089332 exact contract boundary check"
    question: "What boundary input first changes the behavior stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-ext-libsecp521r1']
    severity_guess: "informational"
    suggested_kind: "lead-research"
---

## What the text says

p521_scalar_split_g at scalar_impl.h lines 589 to 612 copies low words into w0 and masks word 4 with 0x1f, so w0 is always below 2^261 regardless of input. It forms w1 by shifting the input right by 261 bits at lines 601 to 607, so for a valid scalar below 2^521, w1 is below 2^260. The generator only path at ecmult_impl.h lines 218 to 226 passes ng into split_g and then into half length wNAF buffers. A malformed ng with bits at or above 2^521 stored in word 8 would break the w1 bound, and the scalar invariant is only checked by P521_SCALAR_VERIFY at line 592 in verify builds. No malformed caller is shown. Informational only.

## The issue

The exact question is answered by the pinned lines cited. No broader defect and no violating caller is shown.

## Does it matter

Informational only. This records the exact internal contract and where it is or is not enforced.

## What would fix it

State or enforce the narrow contract in the claim.

## Words I introduce

None. I use only terms already in the pinned text.

This check is narrow, exact, and limited to the pinned text lines cited above, with no broader security claim made here at all.
