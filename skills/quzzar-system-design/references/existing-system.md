# Existing systems

## 1. Trace and map the current system

Trace the actual source code and build an honest current-state map covering the agreed
scope:
- Storage structures, columns, row schemas, and relationships.
- Backend consumers, authorization checks, and transformations.
- Frontend consumers and payload shapes.
- Cross-service connections and field-level contracts.

Record supporting code locations and mark unexplored areas as explicit gaps rather than
smoothing them over. If the current system is convoluted, keep those awkward paths visible;
exposing real flaws is the point of an audit.

Distinguish structural complexity from measured runtime performance (a messy diagram alone
does not prove a performance bottleneck). For an audit-only request, present the verified
map, concrete structural flaws, and unresolved questions, then stop.

## 2. Iterate on the target design (when changing the system)

Keep the current baseline intact while iterating on the proposed changes so the user can
compare what changes against what exists. Confirm compatibility and migration needs for
any deployed consumers or live data:
- Does the change require backward compatibility?
- Does existing data need to be migrated, and in what order?

For live data, default to additive expansion, verified rollout, data migration and
reconciliation, and a separately tracked contract/cleanup phase. Continue iterating until
the user confirms the target design.

## 3. Plan and implement (when requested)

Specify the delta between the current and approved systems: affected schemas, RLS/access
rules, wire contracts, services, client code, UI, migrations, and superseded code to remove.
Follow [implementation-order.md](implementation-order.md) to sequence work by real
dependencies, skipping unaffected layers.

Verify affected foundations before consumers, keep live-data expansion separate from
after-live migration/deletion, and return to the user if implementation uncovers a material
design change.

## 4. Verify the completed result

Inspect the resulting code directly—do not assume the checklist or proposal proves what
shipped:
- Confirm data structures, authorization boundaries, transformations, and consumer
  projections match the approved target.
- Confirm superseded code was removed (or explicitly tracked under after-live cleanup when
  rollout order defers deletion).
- Fix verified discrepancies and report any pending release, migration, or cleanup steps
  separately from completed code changes.

For high-risk audits or major architectural refactors (especially auth/RLS changes or live
migrations), consider delegating one completion-time check to a fresh-context reviewer
with access to the raw requirements, target design, and actual source code (without
pre-seeding your conclusions). Avoid running multi-agent review gates at every intermediate
phase, and never present self-review as an independent review.
