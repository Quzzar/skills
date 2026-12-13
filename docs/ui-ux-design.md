# Visual quality and UI delivery

## Which skill owns the decision?

- [quzzar-design](../skills/quzzar-design/SKILL.md) judges a visual idea on its merits.
  It can respond to a request for critique without opening an implementation workflow.
- [quzzar-ui-ux-design](../skills/quzzar-ui-ux-design/SKILL.md) manages decisions, images,
  state coverage, and faithful delivery for new or redesigned UI.
- [quzzar-frontend](../skills/quzzar-frontend/SKILL.md) owns client implementation and
  rendered checks. Restoring an approved interaction can go directly to this skill.

Review visual quality and fidelity separately. A faithful rendering may expose a problem
with the reference. Show the evidence and seek a decision before changing an approved
appearance.

## Approval scope

Scale process to scope: new components or states within an established design system can go
directly to `quzzar-frontend` implementation and rendered verification. For new screens,
major redesigns, or open visual directions, develop one user-recognizable section at a time,
get concept alignment before drawing detailed states, and obtain build approval on the
detailed walkthrough before implementing.

Verify finished renders and live interactions against the approved scope. Reserve
fresh-context independent reviewers for completion-time checks on large multi-screen flows
or high-stakes visual work rather than every intermediate stage, and never present
self-review as independent review. Show a before/after rendered comparison before applying
consolidations that visibly change approved appearance.

## Source research

The original image-led workflow drew on Quzzar's product requirements, inspection of
existing component galleries, and selected review techniques from Impeccable 0.1.18.
Section-level checkpoints reflect experience with a project-local workflow.

[Leonxlnx/taste-skill 2.5.1](https://github.com/Leonxlnx/taste-skill/blob/952435f63acece7d2fcb4b4d3c1786c1c43603e0/skills/taste-skill/SKILL.md)
informed the attention to subject-specific composition, real content, and testing
intermediate widths. Quzzar's guidance is independently written. No upstream code, hooks,
assets, or instructions are bundled. The full [Taste project](https://github.com/Leonxlnx/taste-skill)
is a separate option for a marketing site when its approach fits the brief. These skills
do not install or invoke it.

## Upgrading existing copies

Older installations may still have a `quzzar-design` that requires Impeccable and Mobbin.
Version 0.9.0 reuses that name for visual judgment. It works alongside `quzzar-ui-ux-design`.
Check the actual description and references of each discovered copy.

Compare project and global copies with the chosen source revision. Preserve local additions
and project-specific constraints. Reconcile overlapping instructions before replacing a
skill folder. Copy its complete references and metadata together, then start a new session
and verify the resolved paths. Publishing the collection does not update installed copies.
