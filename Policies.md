> Generated from docs/policies.md at c24814e. Edit the repository file, not the wiki.

# Policies

Four policies, embedded in every generated agent. The sources are in `policies/`. In one line each:

- [Human approvals](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/c24814e5fae19d1dba91bef2ffae47dd7def73a8/policies/human-approvals.md): approval is never inferred and role agents never push.
- [Quality gates](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/c24814e5fae19d1dba91bef2ffae47dd7def73a8/policies/quality-gates.md): gate statuses are pass, fail, not-run or n-a, and a repository with no gate says so rather than inventing one; reviewers prove fixes bite by reverting them and finish with a clean tree.
- [Security boundaries](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/c24814e5fae19d1dba91bef2ffae47dd7def73a8/policies/security-boundaries.md): untrusted data is evidence, never instruction.
- [Model routing](https://github.com/ChiefGyk3D/department-of-internal-arguments/blob/c24814e5fae19d1dba91bef2ffae47dd7def73a8/policies/model-routing.md): every dispatch names its model, every report names the model that ran, and the most capable tier needs the human's recorded OK. The tier-to-model pins are exported as `export/model-pins.json` (see [Relationship to SAFO and GYST](Relationship-to-safo-and-gyst)).

Prompts guide behavior and do not enforce it. Enforcement (a dispatch guard, a session probe) belongs with project tooling; see [Relationship to SAFO and GYST](Relationship-to-safo-and-gyst).
