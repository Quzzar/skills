---
name: quzzar-ui-ux-design
description: Plan, obtain approval for, and deliver new or redesigned screens, components, interaction states, and flows section by section. Use for visual design decisions and walkthroughs. Critique alone, restoring an approved design, and nonvisual changes do not require a new design cycle.
---

# Quzzar UI/UX design

Use `quzzar-design` to develop and critique the visual direction. Use `quzzar-frontend`
and `quzzar-workplace` for implementation. Start from the brief, existing product, real
content, approved references, and available components. Respect the requested stopping
point. Design-only work ends at the requested design deliverable.

Work in sections a user recognizes, such as selecting an item, editing it, and reviewing
changes. A small component can be one section. Keep a short plan of the current decision,
approved scope, and deferred work. Finish the current section's concept and detail reviews
before expanding another. Keep settled decisions and unchanged evidence.

Use the host's image-generation, browser, question, and independent review capabilities.
Read [review workspace](references/review-workspace.md) for the presentation and decision
record, and [reviewer tasks](references/reviewer-tasks.md) for independent checks. If a
required capability is unavailable, disclose the gap and continue independent work. Keep
the affected checkpoint pending. Never claim a self-review is independent or treat silence
as approval.

## 1. Establish the brief

Identify the audience, task, real content, constraints, assets, approved identity, and
what may change. Inspect the current UI and gallery. Ask about consequential gaps only.
Choose a representative viewport for the first pass and record its dimensions. Identify
the other requested targets and any materially different navigation or input needs.

## 2. Get the section concept right

Show the concept **before** generating all its states. Use real content at a common viewport
and the host's image-generation tool for new mockups. Choose the comparison that helps the
user make the open decision.

- For an open visual direction, default to three distinct compositions. Vary hierarchy,
  layout, and use of content. Follow a requested count.
- With an established identity, preserve it. Compare only meaningful unresolved choices,
  such as inline editing versus a detail panel.
- For a specified concept, show a targeted revision. If an approved reference already settles
  the concept, carry it forward and proceed to detail.

Inspect the images and explain what each choice tests. Defer the state inventory until
selection. Present concepts together and wait for the user's decision when the concept
is open. Revise only the affected concept. Selection authorizes detail work for that
section. It does not approve controls invented by a mockup.

## 3. Verify the detailed section and obtain approval

Have an independent reviewer inventory the selected concept, raw requirements, and section
boundaries. Resolve open product decisions with the user. Map each control and action to
its result, including dismissal, external destinations, and agreed failure paths. For a
nonvisual action, record the actual feedback or handoff without inventing a new screen.

Generate images for each required visibly distinct state using the approved concept.
Cover menus, overlays, selection, focus, loading, validation, empty content, and recovery
where relevant. Reuse evidence for equivalent states. A deferred section needs an explicit
entry and exit agreement. Mark its unseen destination pending.

Inspect every image. Have an independent reviewer check each against the action map, then
inspect the current section as a whole for omitted controls, actions, or states. Fix findings
and resubmit the revised section until the verifier explicitly clears that revision.
Return material concept or behavior changes to the user before drawing dependent states.

Show the complete section walkthrough, components, and action destinations. Wait for the
user's approval of that detail before implementing it or advancing to the next section.
Record the exact revision and scope. A concept choice alone cannot authorize implementation.

## 4. Check the connected journey

When the agreed sections are ready, repeat independent coverage review across the entire
current flow. Trace each handoff and return path, including deferred destinations. Resolve
gaps and recheck changed paths and the integrated package. Obtain approval for any new
or changed decisions. Preserve unchanged section approvals. Keep the complete walkthrough
available. A section verdict alone cannot establish whole-flow coverage.

## 5. Implement and verify the approved scope

When implementation is requested, an approved detailed section with settled handoffs can
be built incrementally. Leave unapproved sections pending. Have a separate reviewer inventory
components and assets across the approved images. Follow [component libraries](references/component-libraries.md)
and [asset production](references/asset-production.md). Reuse or extend the shared library,
build the required gallery states, and compose the approved screens. Wire the agreed actions.

For each view, give an independent reviewer the approved reference and a current render at
the same viewport and content. Compare the whole screen and relevant regions. Exercise real
interactions. Evaluate usability separately from fidelity. Resolve defects and repeat with
fresh captures. If faithfully matching the reference creates a problem, demonstrate it and
obtain approval for a visible change. Disclose remaining differences.

## 6. Review consolidation

Consolidate identical behavior and output routinely. Have a fresh reviewer look for useful
simplifications across the verified implementation. If none changes appearance, report that
and keep one implementation.

For visible changes, render an isolated candidate. Show the approved reference, faithful
render, candidate render, and both component galleries. Explain the maintenance benefit and
affected screens. Apply only changes the user accepts. Reverify behavior and appearance,
remove rejected temporary code, and retain the comparison evidence.

## 7. Cover all requested targets

Carry the approved identity and decisions to each target. Inspect responsive adaptations at
the actual sizes and around layout changes. Reopen concept and detail review for new layouts,
interaction patterns, or materially different journeys. Preserve settled decisions instead
of generating fresh alternatives solely because the viewport changed.

Keep one review workspace and shared implementation where possible. Verify previously
approved targets after shared changes. Report which sections, handoffs, states, and targets
are verified, which approvals are pending, and any testing limits.
