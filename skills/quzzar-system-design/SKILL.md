---
name: quzzar-system-design
description: Evaluate architecture tradeoffs, design a new system, or audit and change an existing one. Use for data models, service boundaries, and end-to-end flows across components.
---

# Quzzar system design

Understand a system through its data structures, owners, inputs, transformations, outputs,
and consumers. Distinguish what exists, what the user requested, and what you recommend.

## Match the requested depth

- **Focused advice.** For a question about a boundary, library, or tradeoff, inspect
  relevant evidence, compare viable choices under the same assumptions, and recommend one.
  Name the evidence that would change the recommendation. Leave the workspace untouched
  unless changes were requested.
- **New system.** Follow [new-system.md](references/new-system.md) for discovery, proposed
  structure, edge-case coverage, user iteration, and any requested plan or build.
- **Existing system.** Follow [existing-system.md](references/existing-system.md). Trace
  actual source code, verify an honest current map, and distinguish structural complexity
  from measured performance. An audit ends with the map and findings.

Stop at the deliverable the user requested. Approval of a design settles architecture
decisions; it never authorizes implementation, release, or destructive migration on its own.

## Make designs and audits inspectable

Choose the simplest representation that keeps the system inspectable: Mermaid diagrams,
concise typed contracts/tables, or `quzzar-flow` when interactive graph and field-binding
validation genuinely adds value (or when the project requires it).

For lightweight designs or focused audits, respond directly or keep concise notes in the
host's artifact area. For larger multi-turn designs or builds, keep working artifacts in an
ignored directory (such as `.quzzar-system-design/`) containing only the files the task
needs (for example, requirements/scope, current or proposed maps, spec/plan, and final
verification notes). Keep review artifacts out of shipped code and secrets out of reports.

For structured data, read [data contracts](references/data-contracts.md). Define table row
schemas, actual projections, nullability, consumer requirements, and transformation outputs.
Distinguish a foreign key from a delivered payload, and preserve real mismatches in audits.

For an implementation plan or build, read [implementation order](references/implementation-order.md).
Order work by real dependencies, skip unaffected layers, and keep live-data rollout,
migration, and cleanup phases explicit. Reserve fresh-context independent review for
completion-time audits or high-risk boundaries (auth/RLS, live migrations, cross-service
architectures) rather than every intermediate step.
