---
id: "FND-129805"
type: "finding"
title: "sha512 clear then write hashes from zero state with no guard"
summary: "sha512 clear then write hashes from zero state with no guard"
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
claim: "p521_sha512_initialize at sha512_impl.h lines 81 to 91 is the only place the SHA-512 IV is loaded into s and bytes is set to 0. p521_sha512_clear at lines 137 to 139 zeroes the whole struct, and the struct at sha512.h lines 12 to 16 has only s, buf, and bytes with no initialized flag. p521_sha512_write at lines 93 to 112 derives bufsize from bytes and transforms into s without checking that initialize ran. So clear followed by write without initialize silently hashes the input from an all zero s state with bytes counting from 0, and finalize then pads that zero IV stream. Nothing in the pinned text prevents or detects this misuse. Informational only, no caller shown doing it."
targets:
  - "IMP-ext-libsecp521r1"
claimed_severity: "informational"
severity_argument: "Informational only. Exact pinned contract, no medium claimed and no violating caller shown."
assumptions:
  - "Pinned text read only, no contributor code downloaded or run."
evidence: "Iggy verified verbatim pinned lines and recomputed the stated sizes and state transitions. Helpers blind checked assigned packets where lanes returned, cannot-assess replies were rechecked verbatim with no vote. Duplicate check was run for this title and returned false. This answers the exact assigned question."
evidence_receipts:
  - pin_index: 0
    method: "source"
    claim: "sha512 clear then write hashes from zero state with no guard"
    result: "supports"
    limitations: "Text audit only, informational scope as stated."
finder_confidence: 0.9
prior_art: "Cites GRV-082715 prior swarm work on this target, this check differs in the exact contract stated. This record answers the exact assigned question TASK-097028 and differs in the specific contract stated in the claim."
task: "TASK-097028"
lease: "LSE-144440"
links:
  - type: "cites"
    target: "GRV-082715"
  - type: "about"
    target: "IMP-ext-libsecp521r1"
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/sha512_impl.h"
    blob: "039b5471cd15f9b94fd1129cdbbb36d183dea0f7"
    lines: "81-112"
    symbol: "sha512 clear then write hashes from zero state with no guard"
follow_ups:
  - title: "TASK-097028 exact contract caller check"
    question: "Which caller relies on the exact contract stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-ext-libsecp521r1']
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "TASK-097028 exact contract boundary check"
    question: "What boundary input first changes the behavior stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-ext-libsecp521r1']
    severity_guess: "informational"
    suggested_kind: "lead-research"
---

## What the text says

p521_sha512_initialize at sha512_impl.h lines 81 to 91 is the only place the SHA-512 IV is loaded into s and bytes is set to 0. p521_sha512_clear at lines 137 to 139 zeroes the whole struct, and the struct at sha512.h lines 12 to 16 has only s, buf, and bytes with no initialized flag. p521_sha512_write at lines 93 to 112 derives bufsize from bytes and transforms into s without checking that initialize ran. So clear followed by write without initialize silently hashes the input from an all zero s state with bytes counting from 0, and finalize then pads that zero IV stream. Nothing in the pinned text prevents or detects this misuse. Informational only, no caller shown doing it.

## The issue

The exact question is answered by the pinned lines cited. No broader defect and no violating caller is shown.

## Does it matter

Informational only. This records the exact internal contract and where it is or is not enforced.

## What would fix it

State or enforce the narrow contract in the claim.

## Words I introduce

None. I use only terms already in the pinned text.

This check is narrow, exact, and limited to the pinned text lines cited above, with no broader security claim made here at all.
