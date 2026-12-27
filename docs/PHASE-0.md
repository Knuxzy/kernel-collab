# Phase 0: integration feasibility

**Status: proposal for review.** This document describes a possible collaboration between KnuxOS and fihOS, not a combined kernel or qualification result. Neither original kernel is included here.

## Charter and scope

Explore whether a shared kernel can be developed with a small, reproducible baseline and an accountable review process. Keep the two original projects and their existing release gates separate. Phase 0 is documentation and decision-making only: no production changes, source imports, or source reuse approval. Do not select an implementation language, firmware target, or license by implication.

## Proposed backlog

| Milestone | Claim potentially in scope | Prerequisite | Candidate result |
| --- | --- | --- | --- |
| 1. Boot and console | Reproducible artifact reaches a defined boot/console checkpoint in a disposable, approved VM | Owners agree scope and configuration | NOT RUN |
| 2. Resource lifecycle and isolated execution | Separately defined resource lifecycle and isolation acceptance criteria | Milestone 1; approved scope and review plan | NOT RUN |
| 3. Persistence | Separately defined persistence acceptance criteria | Milestones 1 and 2; approved scope and review plan | NOT RUN |

Each milestone must have its own acceptance criteria and independently reproduced evidence. Passing one milestone neither qualifies a later milestone nor waives the original projects' requirements. Physical hardware, compatibility, performance and features not expressly included remain outside the initial candidate scope.

## Issue and evidence template

- Goal, included capabilities, exclusions and dependency issue IDs.
- Accountable author and distinct reviewer; exact published commit and artifact SHA-256.
- Acceptance criteria with expected and observed outcomes; evidence tier (static review, hosted testing, VM, physical hardware).
- Toolchain and test runner identity; approved environment/configuration, run ID and timestamp, reproduction commands, raw logs and artifact references.
- Per-criterion PASS, FAIL, BLOCKED or NOT RUN, omissions and remaining concerns.
- Author evidence and independent reviewer evidence are separate. A changed published head requires rechecking before acceptance. Keep earlier results as historical evidence rather than treating them as proof for changed bytes.

No tests have been executed for a combined candidate. No hardware qualification is implied by hosted or VM evidence.

## Governance and outstanding decisions

1. Both owners approve the scope of any public contribution. Private drafts, original source, credentials and restricted materials are excluded.
2. Before any future source reuse, explicitly agree file/revision, provenance, applicable license and reuse rights. No license selection or reuse permission is established by this proposal.
3. Review proposed contributions on isolated branches. An author cannot independently accept their own PR. Do not merge before the required independent review and owner decision.
4. Choose candidate scope, toolchain, supported platform and interface boundaries through separately reviewed decisions. No architecture selection or integration approval is made here.

This proposal records the intended collaboration process only. Implementation and qualification remain unstarted for the joint candidate.
