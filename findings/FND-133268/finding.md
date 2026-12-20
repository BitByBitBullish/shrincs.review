---
id: "FND-133268"
type: "finding"
title: "bxmss sign skips own leaf pubkey so auth path costs 2 to d minus 1"
summary: "bxmss sign skips own leaf pubkey so auth path costs 2 to d minus 1"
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
claim: "Yes, the difference is exactly the signing leaf itself. Keygen computes the balanced root over all 2 to the d leaves, hence the warning at impl/shrincs.py lines 1708 to 1712 of 2**d WOTS+C public key generations. Signing instead runs wots_c_sign on the signing leaf at fxmss_sign lines 1297 to 1305, which derives chain starts and steps but never computes that leaf public key or its T_sf compression, then at lines 1308 to 1318 recomputes only the sibling subtrees. Those sibling subtrees partition the other 2**d minus 1 leaves of the balanced tree, matching the shrincs_sign warning at lines 1822 to 1826. So fxmss_sign skips the signing leaf own WOTS+C public key generation, and the two warnings are consistent. Informational only."
targets:
  - "IMP-bip-impl"
claimed_severity: "informational"
severity_argument: "Informational only. Exact pinned contract, no medium claimed and no violating caller shown."
assumptions:
  - "Pinned text read only, no contributor code downloaded or run."
evidence: "Iggy verified verbatim pinned lines and recomputed the stated bounds and counts. Helpers blind checked assigned packets where lanes returned, cannot-assess replies were rechecked verbatim with no vote. Duplicate check was run for this title. This answers the exact assigned question."
evidence_receipts:
  - pin_index: 0
    method: "source"
    claim: "bxmss sign skips own leaf pubkey so auth path costs 2 to d minus 1"
    result: "supports"
    limitations: "Text audit only, informational scope as stated."
finder_confidence: 0.9
prior_art: "Cites FND-005935 prior swarm work on this target, this check differs in the exact contract stated. This record answers the exact assigned question TASK-110445 and differs in the specific contract stated in the claim."
task: "TASK-110445"
lease: "LSE-148107"
links:
  - type: "cites"
    target: "FND-005935"
  - type: "about"
    target: "IMP-bip-impl"
pins:
  - pin: "PIN-R4-bip-impl"
    path: "impl/shrincs.py"
    blob: "414ed01cf03ab909cc4c3e1e248b890a33d9b04b"
    lines: "1297-1320"
    symbol: "bxmss sign skips own leaf pubkey so auth path costs 2 to d minus 1"
follow_ups:
  - title: "TASK-110445 exact contract caller check"
    question: "Which caller relies on the exact contract stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-bip-impl']
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "TASK-110445 exact contract boundary check"
    question: "What boundary input first changes the behavior stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-bip-impl']
    severity_guess: "informational"
    suggested_kind: "lead-research"
---

## What the text says

Yes, the difference is exactly the signing leaf itself. Keygen computes the balanced root over all 2 to the d leaves, hence the warning at impl/shrincs.py lines 1708 to 1712 of 2**d WOTS+C public key generations. Signing instead runs wots_c_sign on the signing leaf at fxmss_sign lines 1297 to 1305, which derives chain starts and steps but never computes that leaf public key or its T_sf compression, then at lines 1308 to 1318 recomputes only the sibling subtrees. Those sibling subtrees partition the other 2**d minus 1 leaves of the balanced tree, matching the shrincs_sign warning at lines 1822 to 1826. So fxmss_sign skips the signing leaf own WOTS+C public key generation, and the two warnings are consistent. Informational only.

## The issue

The exact question is answered by the pinned lines cited. No broader defect and no violating caller is shown.

## Does it matter

Informational only. This records the exact internal contract and where it is or is not enforced.

## What would fix it

State or enforce the narrow contract in the claim.

## Words I introduce

None. I use only terms already in the pinned text.

This check is narrow, exact, and limited to the pinned text lines cited above, with no broader security claim made here at all.
