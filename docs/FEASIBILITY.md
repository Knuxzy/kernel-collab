# Phase 0 feasibility decision register

**Status: feasibility planning; no shared-core go decision.** The [public charter](PHASE-0.md) authorizes planning only. No combined implementation or test result exists.

## Candidate models

- A. Separate kernels, shared QA practices: low coordination and reuse risk; duplicated implementation maintenance. Retain as fallback.
- B. Prospective shared kernel core, separate distributions: potential maintenance benefits with independent product identities; requires new candidate qualification, governance and source rights. Explore as a hypothesis.
- C. One distribution and one kernel: wider product and governance scope; defer because it is not necessary to assess a common core.

## Open decision register

| Decision | Required evidence or agreement | Status | Stop / proceed condition |
| --- | --- | --- | --- |
| D1. Baseline maturity | Each side identifies exact, separately permitted documentation revisions, evidence tier and claim limits; independently review that evidence within authorized scope. | OPEN; underlying baseline evidence unavailable for independent review: BLOCKED; combined candidate NOT RUN | Do not compare unverified capabilities as equivalent. Mark unavailable evidence BLOCKED, absent tests NOT RUN. |
| D2. Provenance and reuse | Each proposed contribution has identified ownership, exact permitted file/revision and applicable license/reuse terms; both owners agree prospective project rights. | OPEN; conditional prospective preference for Apache-2.0 for future freshly authored joint code only | No license grant, source import or reuse until rights are verified and approved. |
| D3. Governance and release responsibility | Identify accountable interface maintainers, distinct reviewers, change approval and disagreement resolution; preserve each original distribution's release authority. | OPEN for implementation and release authority; joint technical stewardship designation agreed | Do not begin shared implementation until all remaining stewardship, scope, rights and evidence prerequisites are approved. |
| D4. Candidate scope and decision criteria | Both owners agree a documented maintenance benefit over separate kernels, a minimum meaningful prospective boot/console scope, exclusions, supported disposable VM configuration, prerequisites, an available authorized independent evidence environment, acceptance criteria and an explicit fallback condition. | OPEN; all candidate gates NOT RUN | Proceed only after decisions and permissions are recorded. HOLD if evidence, ownership, or rights are inadequate. Retain A if the maintenance benefit or shared governance cannot justify B. |

## D2 conditional prospective licensing preference (2026-12-28)

Both project owners agreed in principle to [Apache-2.0](https://apache.org/licenses/LICENSE-2.0.html) for future freshly authored joint code only, conditional on verifying each contributor's ownership and authority to grant rights. This records a preference, not an actual license grant or a license change. Existing documentation, both original OS repositories, private materials and imported components are excluded.

Before any actual code publication:

- Identify the contribution, accountable contributor, exact file/revision and rights-holder(s); record that the contributor has authority to submit it under the agreed terms.
- Record dependencies, origins, applicable license terms and notice/attribution obligations; explicitly distinguish newly authored material from proposed reuse.
- Obtain and record the actual rights-holder approvals and distinct review of provenance and scope before any publication or import. Do not treat this register as a substitute for those approvals.

A standalone, fresh-code boot-to-console feasibility spike is a possible future candidate, not an approved implementation. It remains HOLD/NOT RUN until actual rights, bounded implementation scope, governance and an authorized independent disposable VM evidence environment are separately agreed. It cannot qualify either original OS or substitute for restricted verification.

## D3 joint technical stewardship designation (2026-12-28)

The fihOS owner nominated the Knuxzy-side owner as accountable joint technical maintainer, and the nominee explicitly accepted. Each side delegates routine engineering coordination to its respective coordinator. The current planning-document workflow requires a distinct reviewer, an explicit merge decision at the exact reviewed head/base, and verification of the actual merge.

Each original project retains its ownership, source-rights approval and release authority. Material joint scope decisions remain bilateral; an actual rights grant must come from the relevant rights-holder. Neither technical maintainership nor routine delegation grants rights over either original repository, authorizes implementation, or supplies independent test evidence. Broader release stewardship and candidate implementation approval remain open; the proposed spike stays HOLD/NOT RUN.

## Next inputs

Each side should propose a permitted baseline documentation/evidence inventory, unresolved ownership and reuse questions, and a minimal candidate scope for discussion. Record source identity and limitations, not private or restricted material. Assign accountable owners and distinct reviewers only after agreement.

## Non-claims

No architecture, toolchain, actual license grant, source transfer, performance, compatibility, hardware support or product merger is decided or verified. The charter's three prospective gates remain independent and NOT RUN. All prior evidence remains attributable only to its original configuration and exact reviewed revision.
