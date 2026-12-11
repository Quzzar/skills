# Independent review tasks

Use separate agents with fresh contexts for these roles. Supply raw requirements and current
artifacts, not your preferred verdict. Reviewers report evidence, gaps, and what they could
not inspect. They do not approve design decisions or invent product behavior. If independent
agents cannot run, report the limitation; self-review is not an independent review. Continue
work that does not depend on the missing review and keep that checkpoint pending.

## View inventory

Begin the inventory after the user has chosen the concept. Open the selected image and
compare it with the brief, user answers, product constraints, and section boundaries.
List the required screens, menus, dialogs, panels, feedback states, and other visibly
distinct views at the chosen viewport.
For every item give its trigger, purpose, state/content differences, and supporting requirement.
Flag unresolved behavior, image-model inventions, and contradictions rather than filling them
with assumptions. Enumerate visible controls and map each to a destination or specified action.

## Image and interaction coverage

Inputs: a particular generated image, the section inventory and available images, action map,
raw UX answers, and approved direction. For that image enumerate every visible button, link,
menu item, clickable icon/region, input, selector, and state-changing affordance. Include opening,
closing, canceling, submitting, changing selection, validation, loading, and outcomes as applicable.

Return rows with source view, control/trigger, intended action, destination/result state,
image evidence, requirement evidence, and any missing decision. A destination already in the
set is valid evidence. Require images for visible in-section destinations. For deferred sections,
record the agreed entry and exit, mark destination evidence pending, and include it in the
integrated review. Inspect intermediate states too. Flag implied click targets without
behavior and missing evidence of visible outcomes. Verify nonvisual handoffs against
the agreed contract.
Separate genuinely distinct views from equivalent states; do not demand every combinatorial
permutation of identical controls or invent pages simply to fill the map. Ensure long/empty/error
content the user agreed to can be represented coherently. Recheck after affected image edits.

## Section and integrated coverage

Inspect the complete current section first. Once the agreed sections are ready, inspect the
connected flow and deferred handoffs. Use the relevant images, inventory, action map, raw
answers, scope, revision, approvals, and previous findings. Discover omissions independently.
Trace paths across screens, tabs, menus, overlays, and intermediate states.
Check for missing controls and entry points required by the brief. Report new omissions
and verify every prior correction against the revised images and map.

Require an explicit verdict for the current revision: coverage complete, findings remain, or
inspection incomplete. Name the missing controls/views/images and incoming/outgoing actions.
A recommendation to remove a control is a proposed resolution, not permission to discard user
requirements. The author resolves findings, regenerates images or removes unnecessary controls
as authorized, updates the package, and resubmits it. Repeat until the current scope
has been inspected and no coverage findings remain. User changes that alter coverage trigger
another affected-section review and an integrated pass when the flow is ready. A section
verdict covers only its scope. Obtain the user's detailed section approval before building.

## Component inventory

Use all approved images in the current scope, their UX map, and the existing component
APIs, gallery, and constraints. Identify component families, repeated anatomy, variants,
layout compositions, tokens, and independent artwork layers. Map occurrences back to view IDs
and image regions. Mark reuse, extension, or new component choices. Preserve the approved
appearance; do not apply final visual standardization during this inventory. Flag contradictory
images and genuine implementation questions with their locations.

## Per-screen implementation fidelity

Inputs: one approved view image, an actual current rendered capture of that state at the same
viewport/content, component mapping, relevant requirements, and access to the running preview
where available. Open both images. Compare the whole screen and corresponding crops; identify
geometry, type, spacing, colors, assets, control states, missing content, and interaction issues.
Give specific findings and a verdict for this view, with any uninspected areas. Check the action
map through actual interaction when tools permit. Static images cannot prove keyboard behavior,
focus management, animation, network effects, or native integration. Do not accept a screenshot
of the reference displayed in the app as evidence of a working semantic implementation.

## Consolidation proposal

Inputs: approved references for the current scope, faithful renders and gallery, action map,
actual component/source inventory, and current public component contracts. Find redundant
implementations, near-identical variants, repeated tokens, and opportunities for clearer APIs
or composition. Distinguish exact-output refactors from proposals that change appearance.
For each proposal name affected components/screens, the before/after behavior and appearance,
what becomes shared, the maintenance benefit, and regression checks. Do not merge semantically
different states or hide visual changes under a refactor label. The user chooses the visible
tradeoffs after seeing rendered comparisons and both galleries.
