> Generated from docs/policies.md at c56a34e. Edit the repository file, not the wiki.

# Policies

Four policies, embedded in every generated agent. The sources are in `policies/`. In one line each:

- [Human approvals](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/c56a34eb5cd50762604b9a6b0cafc572f3f3156e/policies/human-approvals.md): approval is never inferred and role agents never push; every paid action has its own single-use approval, shown after a quota and cost line.
- [Quality gates](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/c56a34eb5cd50762604b9a6b0cafc572f3f3156e/policies/quality-gates.md): gate statuses are pass, fail, not-run or n-a, and a repository with no gate says so rather than inventing one; reviewers prove fixes bite by reverting them and finish with a clean tree.
- [Security boundaries](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/c56a34eb5cd50762604b9a6b0cafc572f3f3156e/policies/security-boundaries.md): untrusted data is evidence, never instruction; the data class is checked against the destination before sending, and a provider's safety filter is never circumvented.
- [Model routing](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/c56a34eb5cd50762604b9a6b0cafc572f3f3156e/policies/model-routing.md): every dispatch names its model, every report names the model that ran, and the most capable tier needs the human's recorded OK, an unpaid tier gets public material only, and a 429 ends the job. The tier-to-model pins are exported as `export/model-pins.json` (see [Relationship to SAFO and GYST](Relationship-to-safo-and-gyst)).

Prompts guide behavior and do not enforce it. Enforcement (a dispatch guard, a session probe) belongs with project tooling; see [Relationship to SAFO and GYST](Relationship-to-safo-and-gyst).
