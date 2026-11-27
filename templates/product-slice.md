# Product slice contract

Candidate template 0.8.0. Use inside existing requirements/run records; no new runtime
artifact type or mode. Governing rules: [contract §5](../contracts/operating-contract.md#product-slices-the-unit-of-delivery).

- Slice ID, revision and confirmed scope/authority:
- User/operator, trigger and smallest observable outcome:
- Demonstration: executable journey, expected result and evidence:
- Minimality: smaller boundaries considered; why remaining steps belong together:
- Requirements, acceptance/denial/failure/recovery checks and explicit exclusions:
- Already delivered dependencies and exact shared baselines reused:
- Current-slice design decisions needed now; deferred future outcomes:

| Related discipline / tier | Required contribution or justified unaffected status | Responsible role | Exact baseline / completion evidence |
|---|---|---|---|
| Requirements and product intent | | Requirements | |
| Brand/content and experience/accessibility | | Branding / Experience | |
| Architecture, interfaces, data and application tiers | | Architecture / Development | |
| Independent integrated verification | | Testing | |
| Release configuration, migration/recovery and operator handoff | | Deployment / Testing | |
| Telemetry, observation criteria and service ownership | | Monitoring / Deployment | |
| Demonstration, readiness and feedback | | Coordinator / Retrospective | |

Enumerate the actual affected application tiers; do not hide a missing tier behind a
single completion percentage. Reused evidence must still apply to the current slice.

- Internal implementation increments/checkpoints (not separately delivered slices):
- Exact integrated candidate and G1/G2/G3 references:
- Independent technical/operational readiness evidence and unresolved blockers:
- Slice disposition: incomplete / ready_for_release (only with all required evidence):
- Release disposition: deferred / authorized / deployed / observed, with actual gate refs:
- G4 authority status; G5/G6 pending if not executed; no inferred pass:
- Retrospective/feedback, owners and effect on the next selected slice:

A feature that needs another unfinished slice to become useful or safe is not ready.
Actual release may be deferred; complete product readiness may not.
