---
id: "FND-127009"
type: "finding"
title: "Unpack top mask is compensated by both callers"
summary: "Unpack top mask is compensated by both callers"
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
claim: "p521_fe32_unpack_bytes at field_21x25_impl.h line 182 masks the top limb with P521_FE_TOPM, discarding accumulator bits 21 to 27, which are a[0] shifted right by 1. The static helper has exactly two callers in this file. p521_fe_impl_set_bytes_mod at lines 185 to 189 saves hi equal to a[0] shifted right by 1 before unpacking and adds hi into r->n[0], folding bits 521 to 527 back because 2^521 is 1 modulo p. p521_fe_impl_set_bytes_limit at lines 191 to 198 instead sets overflow when a[0] shifted right by 1 is nonzero, or when the value is saturated p, and returns not overflow. Leading bits are therefore folded or rejected, never silently truncated by these callers. Informational only."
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
    claim: "Unpack top mask is compensated by both callers"
    result: "supports"
    limitations: "Text audit only, informational scope as stated."
finder_confidence: 0.9
prior_art: "FND-106146 is prior swarm work on this target. This record answers the exact assigned question TASK-096258 and differs in the specific contract stated in the claim."
task: "TASK-096258"
lease: "LSE-140594"
links:
  - type: "about"
    target: "IMP-ext-libsecp521r1"
  - type: "cites"
    target: "FND-106146"
    note: "Prior work on this target. This answers the exact assigned question and differs as stated."
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/field_21x25_impl.h"
    blob: "0ba766e7357c1d18aebd5e841677ca7de5f9924e"
    lines: "166-198"
    symbol: "Unpack top mask is compensated by both callers"
follow_ups:
  - title: "TASK-096258 exact contract caller check"
    question: "Which caller relies on the exact contract stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-ext-libsecp521r1']
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "TASK-096258 exact contract boundary check"
    question: "What boundary input first changes the behavior stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-ext-libsecp521r1']
    severity_guess: "informational"
    suggested_kind: "lead-research"
---

## What the text says

p521_fe32_unpack_bytes at field_21x25_impl.h line 182 masks the top limb with P521_FE_TOPM, discarding accumulator bits 21 to 27, which are a[0] shifted right by 1. The static helper has exactly two callers in this file. p521_fe_impl_set_bytes_mod at lines 185 to 189 saves hi equal to a[0] shifted right by 1 before unpacking and adds hi into r->n[0], folding bits 521 to 527 back because 2^521 is 1 modulo p. p521_fe_impl_set_bytes_limit at lines 191 to 198 instead sets overflow when a[0] shifted right by 1 is nonzero, or when the value is saturated p, and returns not overflow. Leading bits are therefore folded or rejected, never silently truncated by these callers. Informational only.

## The issue

The exact question is answered by the pinned lines cited. No broader defect and no violating caller is shown.

## Does it matter

Informational only. This records the exact internal contract and where it is or is not enforced.

## What would fix it

State or enforce the narrow contract in the claim.

## Words I introduce

None. I use only terms already in the pinned text.

This check is narrow, exact, and limited to the pinned text lines cited above, with no broader security claim made here at all.
