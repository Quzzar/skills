---
name: quzzar-system-design
description: Evaluate architecture tradeoffs, design a new system, or audit and change an existing one. Use for data models, service boundaries, and end-to-end flows across components.
---

# Quzzar system design

Read `quzzar-workplace` and the project's actual constraints. Understand a system through
its data structures, owners, inputs, transformations, outputs, and consumers. Distinguish
what exists, what the user requested, and what you recommend.

## Match the requested depth

- **Focused advice.** For a question about a boundary, library, or tradeoff, inspect relevant
  evidence, compare the viable choices under the same assumptions, and recommend one. Name
  the evidence that would change the recommendation. Answer the question directly. Leave the workspace
  untouched unless the user also requests changes.
- **New system.** Follow [new-system.md](references/new-system.md) for discovery, proposed
  structure, user iteration, independent review, and any requested plan or build.
- **Existing system.** Follow [existing-system.md](references/existing-system.md). Trace
  the source, verify an honest current map, and distinguish structural complexity from
  measured performance. An audit ends with the map and findings.

Stop at the deliverable the user requested. Approval of a diagram settles design decisions.
It never authorizes implementation, release, or destructive migration on its own.

## Make a full design or audit inspectable

Prefer the published `quzzar-flow` package for interactive diagrams. Show the actual graph,
field bindings, and decisions. Use the project's required tooling when specified. Preserve
the same evidence if another tool is a better fit. Identify unsupported checks and keep
them visibly unverified. If a particular tool or review is required, report unavailability
and keep that checkpoint pending.

Use a project-approved ignored workspace or the host's artifact area. For local design work
a suitable default is `.quzzar-system-design/`. Keep review artifacts out of shipped code.
Respect read-only scope and avoid changing repository configuration just to store an audit.
Keep secrets and private payloads out of examples and reports.

Maintain the applicable artifacts together.

- `requirements.md` and `scope.md` for user input, decisions, and open questions.
- `current/` for a verified existing-system map with source evidence.
- `proposed/` for iterations. Preserve the current baseline and record factual corrections.
- `system.md` and `plan.md` for the approved specification and ordered implementation checks.
- `reviews/` for independent findings and `implemented/` for a fresh map of actual results.

For structured data, read [data contracts](references/data-contracts.md). Define table row
schemas, actual projections, nullability, consumer requirements, and transformation outputs.
Distinguish a foreign key from a delivered payload. Validate bindings at each meaningful
revision. Preserve mismatches in audits. Graph validation alone cannot establish query
behavior, authorization, or correct transformations.

For an implementation plan or build, read [implementation order](references/implementation-order.md).
Plan verification in dependency order and skip unaffected layers. Identify compatibility,
cutover, and safe cleanup conditions for live systems. Keep proposed changes to product
behavior, including fallback paths or extra UI, explicit and subject to user approval.
