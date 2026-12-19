---
id: "FND-127280"
type: "finding"
title: "Jacobi limb 1 stays zero after len shrinks to 1"
summary: "Jacobi limb 1 stays zero after len shrinks to 1"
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
claim: "Reading f.v[1] and g.v[1] at modinv64_impl.h line 647 is safe. Length only shrinks at line 673 when cond is 0, and cond at lines 667 to 671 includes fn and gn, the top limbs f.v[len-1] and g.v[len-1], so a shrink from len 2 to 1 requires f.v[1] and g.v[1] to both be 0. p521_modinv64_update_fg_62_var at lines 445 to 457 with len 1 runs zero loop iterations and writes only f.v[0] and g.v[0], leaving limb 1 at 0. The arrays also hold P521_MODINV64_LIMBS limbs, so index 1 is in bounds regardless. Informational only."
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
    claim: "Jacobi limb 1 stays zero after len shrinks to 1"
    result: "supports"
    limitations: "Text audit only, informational scope as stated."
finder_confidence: 0.9
prior_art: "FND-106146 is prior swarm work on this target. Prior swarm work exists on this target. This record answers the exact assigned question TASK-096341 and differs in the specific contract stated in the claim."
task: "TASK-096341"
lease: "LSE-140866"
links:
  - type: "about"
    target: "IMP-ext-libsecp521r1"
  - type: "cites"
    target: "FND-106146"
    note: "Prior work on this target. This answers the exact assigned question and differs as stated."
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/modinv64_impl.h"
    blob: "b86d096474e36aac0f0ac0b19f8201af70af7ffb"
    lines: "644-673"
    symbol: "Jacobi limb 1 stays zero after len shrinks to 1"
follow_ups:
  - title: "TASK-096341 exact contract caller check"
    question: "Which caller relies on the exact contract stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-ext-libsecp521r1']
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "TASK-096341 exact contract boundary check"
    question: "What boundary input first changes the behavior stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-ext-libsecp521r1']
    severity_guess: "informational"
    suggested_kind: "lead-research"
---

## What the text says

Reading f.v[1] and g.v[1] at modinv64_impl.h line 647 is safe. Length only shrinks at line 673 when cond is 0, and cond at lines 667 to 671 includes fn and gn, the top limbs f.v[len-1] and g.v[len-1], so a shrink from len 2 to 1 requires f.v[1] and g.v[1] to both be 0. p521_modinv64_update_fg_62_var at lines 445 to 457 with len 1 runs zero loop iterations and writes only f.v[0] and g.v[0], leaving limb 1 at 0. The arrays also hold P521_MODINV64_LIMBS limbs, so index 1 is in bounds regardless. Informational only.

## The issue

The exact question is answered by the pinned lines cited. No broader defect and no violating caller is shown.

## Does it matter

Informational only. This records the exact internal contract and where it is or is not enforced.

## What would fix it

State or enforce the narrow contract in the claim.

## Words I introduce

None. I use only terms already in the pinned text.

This check is narrow, exact, and limited to the pinned text lines cited above, with no broader security claim made here at all.
