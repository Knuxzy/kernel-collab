# Phase 0 feasibility decision register

**Status: proposed, not a decision.** The [public charter](PHASE-0.md) authorizes planning only. No combined implementation or test result exists.

## Candidate models

- A. Separate kernels, shared QA practices: low coordination and reuse risk; duplicated implementation maintenance. Retain as fallback.
- B. Prospective shared kernel core, separate distributions: potential maintenance benefits with independent product identities; requires new candidate qualification, governance and source rights. Explore as a hypothesis.
- C. One distribution and one kernel: wider product and governance scope; defer because it is not necessary to assess a common core.

## Open decision register

| Decision | Required evidence or agreement | Status | Stop / proceed condition |
| --- | --- | --- | --- |
| D1. Baseline maturity | Each side identifies exact, separately permitted documentation revisions, evidence tier and claim limits; independently review that evidence within authorized scope. | OPEN; underlying baseline evidence unavailable for independent review: BLOCKED; combined candidate NOT RUN | Do not compare unverified capabilities as equivalent. Mark unavailable evidence BLOCKED, absent tests NOT RUN. |
| D2. Provenance and reuse | Each proposed contribution has identified ownership, exact permitted file/revision and applicable license/reuse terms; both owners agree prospective project rights. | OPEN | No source import or reuse until rights are clear and approved. |
| D3. Governance and release responsibility | Identify accountable interface maintainers, distinct reviewers, change approval and disagreement resolution; preserve each original distribution's release authority. | OPEN | Do not begin shared implementation until both owners accept accountable stewardship and review rules. |
| D4. Candidate scope and decision criteria | Both owners agree a documented maintenance benefit over separate kernels, a minimum meaningful prospective boot/console scope, exclusions, supported disposable VM configuration, prerequisites, an available authorized independent evidence environment, acceptance criteria and an explicit fallback condition. | OPEN; all candidate gates NOT RUN | Proceed only after decisions and permissions are recorded. HOLD if evidence, ownership, or rights are inadequate. Retain A if the maintenance benefit or shared governance cannot justify B. |

## Next inputs

Each side should propose a permitted baseline documentation/evidence inventory, unresolved ownership and reuse questions, and a minimal candidate scope for discussion. Record source identity and limitations, not private or restricted material. Assign accountable owners and distinct reviewers only after agreement.

## Non-claims

No architecture, toolchain, license, source transfer, performance, compatibility, hardware support or product merger is decided or verified. The charter's three prospective gates remain independent and NOT RUN. All prior evidence remains attributable only to its original configuration and exact reviewed revision.
