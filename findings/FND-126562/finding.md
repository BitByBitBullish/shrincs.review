---
id: "FND-126562"
type: "finding"
title: "HD hardened and normal frames are length separated and tag separated"
summary: "HD hardened and normal frames are length separated and tag separated"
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
claim: "C derive_priv at modules/hd/main_impl.h lines 166 to 179 writes the index as 4 byte big endian, then for a top bit index initializes hd/hardened and frames 64 byte chain code, 66 byte parent private key bytes and the 4 byte index, while for a lower index it initializes hd/normal and frames 64 byte chain code, 66 byte packed public key and the same 4 byte index. Python derive at reference.py lines 170 to 179 length frames the domain, algorithm, tag, output size and every part, and hd_child_priv at lines 304 to 309 uses be66(d) under hd/hardened at or above 2^31 and encode_packed under hd/normal below it, with struct pack >I for the index. The distinct tags, fixed 66 byte key frame and length framing make the concatenation unambiguous, and an index outside unsigned 32 bits cannot be packed by the Python path. Public derivation separately rejects a top bit index. Informational only."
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
    claim: "HD hardened and normal frames are length separated and tag separated"
    result: "supports"
    limitations: "Text audit only, informational scope as stated."
finder_confidence: 0.9
prior_art: "FND-106146 is prior swarm work on this target. This record answers the exact assigned question TASK-088170 and differs in the specific contract stated in the claim."
task: "TASK-088170"
lease: "LSE-140146"
links:
  - type: "about"
    target: "IMP-ext-libsecp521r1"
  - type: "cites"
    target: "FND-106146"
    note: "Prior work on this target. This answers the exact assigned question and differs as stated."
pins:
  - pin: "PIN-EXT-ext-libsecp521r1"
    path: "p521/src/modules/hd/main_impl.h"
    blob: "31370d670de098ffc26d7814324f28f8257b9b87"
    lines: "166-179"
    symbol: "HD hardened and normal frames are length separated and tag separated"
follow_ups:
  - title: "TASK-088170 exact contract caller check"
    question: "Which caller relies on the exact contract stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-ext-libsecp521r1']
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "TASK-088170 exact contract boundary check"
    question: "What boundary input first changes the behavior stated in this record?"
    why: "Boundary check on the exact pinned contract."
    targets: ['IMP-ext-libsecp521r1']
    severity_guess: "informational"
    suggested_kind: "lead-research"
---

## What the text says

C derive_priv at modules/hd/main_impl.h lines 166 to 179 writes the index as 4 byte big endian, then for a top bit index initializes hd/hardened and frames 64 byte chain code, 66 byte parent private key bytes and the 4 byte index, while for a lower index it initializes hd/normal and frames 64 byte chain code, 66 byte packed public key and the same 4 byte index. Python derive at reference.py lines 170 to 179 length frames the domain, algorithm, tag, output size and every part, and hd_child_priv at lines 304 to 309 uses be66(d) under hd/hardened at or above 2^31 and encode_packed under hd/normal below it, with struct pack >I for the index. The distinct tags, fixed 66 byte key frame and length framing make the concatenation unambiguous, and an index outside unsigned 32 bits cannot be packed by the Python path. Public derivation separately rejects a top bit index. Informational only.

## The issue

The exact question is answered by the pinned lines cited. No broader defect and no violating caller is shown.

## Does it matter

Informational only. This records the exact internal contract and where it is or is not enforced.

## What would fix it

State or enforce the narrow contract in the claim.

## Words I introduce

None. I use only terms already in the pinned text.

This check is narrow, exact, and limited to the pinned text lines cited above, with no broader security claim made here at all.
