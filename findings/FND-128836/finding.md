---
id: "FND-128836"
type: "finding"
title: "xpriv_parse memcpy 146 handles unaligned in146 caller buffer"
summary: "xpriv_parse memcpy 146 handles unaligned in146 caller buffer"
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
claim: "secp521r1_hd_xpriv_parse at hd main_impl.h lines 306 to 326 checks xpriv nonnull, zeroes it, checks in146 nonnull at line 313, then memcpy tmp.data in146 146 at line 314 before validate at line 315. memcpy is defined for arbitrary byte alignment and copies as unsigned char, so an unaligned in146 needs no alignment or strict aliasing assumption, and tmp is a distinct local object so source and destination cannot overlap. The remaining caller duty is that in146 point to 146 readable bytes, which no length argument can check. Informational only, exact contract holds."
targets:
  - "IMP-ext-libsecp521r1"
claimed_severity: "informational"
severity_argument: "Informational only. Exact pinned contract, no medium claimed and no violating caller shown."
assumptions:
  - "Pinned text read only, no contributor code downloaded or run."
evidence: "Iggy verified verbatim pinned lines and recomputed the stated arithmetic and bounds. Helpers blind checked assigned packets where lanes returned, cannot-assess replies were rechecked verbatim with no vote. Duplicate check was run for this title. This answers the exact assigned question."
evidence_receipts:
  - pin_index: 0
    method: "source"
    claim: "xpriv_parse memcpy 146 handles unaligned in146 caller buffer"
    result: "supports"
    limitations: "Text audit only, informational scope as stated."
finder_confidence: 0.9
prior_art: "Prior swarm work exists on this target, including FND-106146, and this check differs from it in the exact contract below. This record answers the exact assigned question TASK-096614 and differs in the specific contract stated in the claim."
task: "TASK-096614"
lease: "LSE-143388"
links:
  - type: "cites"
    target: "FND-106146"
  - type: "about"
    target: "IMP-ext-libsecp521r1"
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/modules/hd/main_impl.h"
    blob: "31370d670de098ffc26d7814324f28f8257b9b87"
    lines: "306-326"
    symbol: "xpriv_parse memcpy 146 handles unaligned in146 caller buffer"
follow_ups:
  - title: "TASK-096614 exact contract caller check"
    question: "Which caller relies on the exact contract stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-ext-libsecp521r1']
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "TASK-096614 exact contract boundary check"
    question: "What boundary input first changes the behavior stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-ext-libsecp521r1']
    severity_guess: "informational"
    suggested_kind: "lead-research"
---

## What the text says

secp521r1_hd_xpriv_parse at hd main_impl.h lines 306 to 326 checks xpriv nonnull, zeroes it, checks in146 nonnull at line 313, then memcpy tmp.data in146 146 at line 314 before validate at line 315. memcpy is defined for arbitrary byte alignment and copies as unsigned char, so an unaligned in146 needs no alignment or strict aliasing assumption, and tmp is a distinct local object so source and destination cannot overlap. The remaining caller duty is that in146 point to 146 readable bytes, which no length argument can check. Informational only, exact contract holds.

## The issue

The exact question is answered by the pinned lines cited. No broader defect and no violating caller is shown.

## Does it matter

Informational only. This records the exact internal contract and where it is or is not enforced.

## What would fix it

State or enforce the narrow contract in the claim.

## Words I introduce

None. I use only terms already in the pinned text.

This check is narrow, exact, and limited to the pinned text lines cited above, with no broader security claim made here at all.
