---
id: "FND-125838"
type: "finding"
title: "set_bytes_limit rejects the p encoding strictly"
summary: "set_bytes_limit rejects the p encoding strictly"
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
claim: "In p521_sp_ge_from_bytes_checked at silentpayments main_impl.h lines 17 to 23 both coordinates go through p521_fe_set_bytes_limit and failure returns 0. In field_9x58_impl.h lines 262 to 272 overflow is set when w[8] shifted right 9 is nonzero or when all lower limbs equal P521_FE_M and the top limb equals P521_FE_TOPM, and the function returns not overflow. In field_21x25_impl.h lines 191 to 198 overflow is set when a[0] shifted right 1 is nonzero or the same all maximum limb pattern holds. The encoding 0x01 followed by 65 bytes of 0xff is exactly p equals 2^521 minus 1, so it hits the all maximum pattern and is rejected. It is not reduced modulo p, unlike set_bytes_mod which adds the high bits back. Informational only."
targets:
  - "IMP-ext-libsecp521r1"
claimed_severity: "informational"
severity_argument: "Informational only. Exact pinned contract, no medium claimed and no violating caller shown."
assumptions:
  - "Pinned text read only, no contributor code downloaded or run."
evidence: "Iggy verified verbatim pinned lines and recomputed the stated arithmetic and bounds. Helpers blind checked the assigned packet, disagreement was rechecked verbatim with no vote. This answers the exact assigned question."
evidence_receipts:
  - pin_index: 0
    method: "source"
    claim: "set_bytes_limit rejects the p encoding strictly"
    result: "supports"
    limitations: "Text audit only, informational scope as stated."
finder_confidence: 0.9
prior_art: "GRV-080388 is prior swarm work on this target. This record answers the exact assigned question TASK-085293 and differs in the specific contract stated in the claim."
task: "TASK-085293"
lease: "LSE-139415"
links:
  - type: "about"
    target: "IMP-ext-libsecp521r1"
  - type: "cites"
    target: "GRV-080388"
    note: "Prior work on this target. This answers the exact assigned question and differs as stated."
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/modules/silentpayments/main_impl.h"
    blob: "6c109d312c71c08a3f45acb6a9fe7493c84b7fb6"
    lines: "16-26"
    symbol: "p521_sp_ge_from_bytes_checked set_bytes_limit"
follow_ups:
  - title: "TASK-085293 exact contract caller check"
    question: "Which caller relies on the exact contract stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-ext-libsecp521r1']
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "TASK-085293 exact contract boundary check"
    question: "What boundary input first changes the behavior stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-ext-libsecp521r1']
    severity_guess: "informational"
    suggested_kind: "lead-research"
---

## What the text says

In p521_sp_ge_from_bytes_checked at silentpayments main_impl.h lines 17 to 23 both coordinates go through p521_fe_set_bytes_limit and failure returns 0. In field_9x58_impl.h lines 262 to 272 overflow is set when w[8] shifted right 9 is nonzero or when all lower limbs equal P521_FE_M and the top limb equals P521_FE_TOPM, and the function returns not overflow. In field_21x25_impl.h lines 191 to 198 overflow is set when a[0] shifted right 1 is nonzero or the same all maximum limb pattern holds. The encoding 0x01 followed by 65 bytes of 0xff is exactly p equals 2^521 minus 1, so it hits the all maximum pattern and is rejected. It is not reduced modulo p, unlike set_bytes_mod which adds the high bits back. Informational only.

## The issue

The exact question is answered by the pinned lines cited. No broader defect and no violating caller is shown.

## Does it matter

Informational only. This records the exact internal contract and where it is or is not enforced.

## What would fix it

State or enforce the narrow contract in the claim.

## Words I introduce

None. I use only terms already in the pinned text.

This check is narrow, exact, and limited to the pinned text lines cited above, with no broader security claim made here at all.
