# New systems

Stop at the deliverable the user requested. Read [data-contracts.md](data-contracts.md)
before authoring a non-trivial data model so table rows, projections, nullability, and
consumer contracts stay explicit.

## 1. Clarify scope and constraints

Capture what the user asked for separately from your assumptions. Identify the data
structures, owners, inputs, outputs, transformations, and boundaries. Use existing project
evidence first, and ask only the material unresolved questions that would change the design.
If the brief is already complete, proceed directly to the proposed structure.

## 2. Propose the structure and cover edge cases

Draft the proposed system map showing components, data structures, inputs, outputs,
transformations, and UI journeys where relevant (see [ui-journeys.md](ui-journeys.md) if
using `quzzar-flow`). Visual design and implementation approval belong to
`quzzar-ui-ux-design`.

Before presenting the design, check it against the brief and realistic edge cases:
- Empty/zero states and large/high-volume states.
- Long text, optional/missing fields, and size or rate limits (use user-agreed limits, not
  invented defaults).
- Auth/permission boundaries, external dependency failures, and retry/recovery paths.
- Field-level alignment between storage schemas, API payloads, and consumers.

Flag unresolved product behavior instead of silently inventing fallbacks or extra screens,
and iterate with the user until the design is confirmed.

## 3. Specify and plan (when requested)

Once the design is confirmed, write a concise specification and implementation plan
covering the affected structures, contracts, failure behavior, and verification criteria.

If existing data or deployed consumers must be accommodated, ask about backward
compatibility and migration requirements before finalizing the plan. Default to additive
expansion with a separately tracked after-live migration and removal phase. A genuinely new
system with no live data needs no invented compatibility period.

Use [implementation-order.md](implementation-order.md) to order dependencies cleanly
(database -> access control -> contracts/endpoints -> services -> typed client -> UI),
skipping unaffected layers.

## 4. Implement (when requested)

Build in dependency order, verifying affected foundations before their consumers. Keep
code aligned with the approved contracts and failure behavior. If implementation exposes a
material design change, pause and confirm it with the user rather than silently
substituting a different architecture.

## 5. Verify the completed result

Audit the resulting implementation against the actual code, contracts, and requirements—do
not merely tick off a checklist or relabel the proposal:

- Verify storage schemas, access/RLS policies, wire contracts, transformations, and
  end-to-end data flows match what was agreed.
- Verify any required migration behavior and clearly separate pending rollout, migration,
  or cleanup tasks from completed build work.
- Fix verified discrepancies and re-verify affected checks.

For large cross-service architectures, auth/RLS boundaries, or live migrations, consider
delegating a single completion-time review to a fresh-context sub-agent (checking both
requirements coverage and end-to-end data bindings against raw requirements and actual
code, without feeding it your verdict). Do not run mandatory multi-agent reviews at every
intermediate design and planning step, and never present self-review as an independent
review.
