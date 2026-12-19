---
id: "FND-126194"
type: "finding"
title: "Precompute generator ignores fclose and fprintf failures and returns zero"
summary: "Precompute generator ignores fclose and fprintf failures and returns zero"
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
claim: "precompute_ecmult_gen.c writes the generated table with fprintf calls at lines 51 to 70 and print_fe32 at lines 30 to 34, none of whose return values is checked. Line 72 then calls fclose(fp) without checking for EOF and line 73 unconditionally returns 0. A buffered flush failure first reported by fclose, for example on a full disk, therefore still exits with success status and can leave a truncated generated file that a build treats as freshly generated. Informational build integrity only, no runtime effect shown."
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
    claim: "Precompute generator ignores fclose and fprintf failures and returns zero"
    result: "supports"
    limitations: "Text audit only, informational scope as stated."
finder_confidence: 0.9
prior_art: "FND-106146 is prior swarm work on this target. This record on this target. This record answers the exact assigned question TASK-096182 and differs in the specific contract stated in the claim."
task: "TASK-096182"
lease: "LSE-139773"
links:
  - type: "about"
    target: "IMP-ext-libsecp521r1"
  - type: "cites"
    target: "FND-106146"
    note: "Prior work on this target. This answers the exact assigned question and differs as stated."
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/precompute_ecmult_gen.c"
    blob: "a1c13793a1f83750c325f8109134efbcaf041838"
    lines: "51-73"
    symbol: "Precompute generator ignores fclose and fprintf failures and returns zero"
follow_ups:
  - title: "TASK-096182 exact contract caller check"
    question: "Which caller relies on the exact contract stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-ext-libsecp521r1']
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "TASK-096182 exact contract boundary check"
    question: "What boundary input first changes the behavior stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-ext-libsecp521r1']
    severity_guess: "informational"
    suggested_kind: "lead-research"
---

## What the text says

precompute_ecmult_gen.c writes the generated table with fprintf calls at lines 51 to 70 and print_fe32 at lines 30 to 34, none of whose return values is checked. Line 72 then calls fclose(fp) without checking for EOF and line 73 unconditionally returns 0. A buffered flush failure first reported by fclose, for example on a full disk, therefore still exits with success status and can leave a truncated generated file that a build treats as freshly generated. Informational build integrity only, no runtime effect shown.

## The issue

The exact question is answered by the pinned lines cited. No broader defect and no violating caller is shown.

## Does it matter

Informational only. This records the exact internal contract and where it is or is not enforced.

## What would fix it

State or enforce the narrow contract in the claim.

## Words I introduce

None. I use only terms already in the pinned text.

This check is narrow, exact, and limited to the pinned text lines cited above, with no broader security claim made here at all.
