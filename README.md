# quzzar-skills

Quzzar's reusable agent skills for engineering, design, illustration, and motion. The
instructions are agent agnostic. Codex is the default for examples; use the equivalent
skill discovery, question, browser, and delegation capabilities in other hosts.

## Use with Codex

Install the skills you need from this repository with Codex's built-in `skill-installer`.
For example, ask:

> Use $skill-installer to install quzzar-workplace from Quzzar/skills, path skills/quzzar-workplace.

For local development, Codex discovers skill folders under a project's `.agents/skills/`
and the user's `~/.agents/skills/`, including symlinked folders. See the
[official skill documentation](https://learn.chatgpt.com/docs/build-skills) for discovery
and installation details. Keep the source checkout and installed copies distinct: edits
to copied installations do not automatically update this repo, or vice versa.

For an upgrade, compare the installed folders with the source first. In particular, older
copies of `quzzar-design` require Mobbin and Impeccable. The current skill uses the same
name for an independent visual critique workflow. Reconcile local changes before replacing
copies. Update related project instructions and check which skill paths the agent actually
loads in a fresh session. See [UI workflow and upgrades](docs/ui-ux-design.md).

## The skills

| Skill | What it does |
| --- | --- |
| [`quzzar-workplace`](skills/quzzar-workplace/SKILL.md) | Engineering requirements, preferences, tradeoffs, and guidance on when to ask. Start here. |
| [`quzzar-frontend`](skills/quzzar-frontend/SKILL.md) | Client architecture, interaction, accessible feedback, styling, state, and rendered verification. |
| [`quzzar-design`](skills/quzzar-design/SKILL.md) | Art direction and visual critique for websites, working applications, components, and immersive interfaces. |
| [`quzzar-ui-ux-design`](skills/quzzar-ui-ux-design/SKILL.md) | Section concepts, walkthroughs, faithful implementation, and visible consolidation decisions for new screens or major redesigns. |
| [`quzzar-backend`](skills/quzzar-backend/SKILL.md) | Contracts, permissions, storage invariants, migrations, workers, secrets, and model observability. |
| [`quzzar-system-design`](skills/quzzar-system-design/SKILL.md) | Architecture advice, inspectable data-flow maps, honest audits, design iteration, and completion verification. |
| [`rust-skills`](skills/rust-skills/SKILL.md) | Compact Rust workflow plus an on-demand 265-rule reference library for unsafe, async, performance, and reviews. |
| [`illustrated-svg`](skills/illustrated-svg/SKILL.md) | Cohesive generated illustration sets, transparent asset extraction, vector reconstruction, and source/render verification. Includes a tracing helper and distinguishes editable vectors from articulated animation rigs. |
| [`animation-principles`](skills/animation-principles/SKILL.md) | Timing, easing, weight, anticipation, follow-through, and natural movement across tools. |
| [`color-motion`](skills/color-motion/SKILL.md) | Palettes, perceptual color interpolation, grading, and render color management. |
| [`shot-composition`](skills/shot-composition/SKILL.md) | Focal hierarchy, grids, safe areas, depth, and camera framing. |
| [`motion-art-direction`](skills/motion-art-direction/SKILL.md) | Motion language, tone, pacing, hierarchy, restraint, and shot consistency. |
| [`after-effects`](skills/after-effects/SKILL.md) | After Effects expressions, rigging, automation, and export. |
| [`beat-sync-editing`](skills/beat-sync-editing/SKILL.md) | Editing rhythm, beat-aligned cuts, transitions, and retiming. |
| [`remotion-video`](skills/remotion-video/SKILL.md) | Frame-based React video compositions and MP4/GIF rendering. |
| [`logo-animation`](skills/logo-animation/SKILL.md) | Logo reveals, stingers, splash screens, and loaders. |
| [`motion-background`](skills/motion-background/SKILL.md) | Subtle loops, gradients, shader backgrounds, and particles. |

The nine motion skills are vendored from [iart.ai](https://github.com/iart-ai/motion-design-skills).
See [motion skill maintenance](docs/motion-skills.md) for source revision, licensing, and updates.

## How the skills fit together

Start with `quzzar-workplace` and the actual project's instructions. Protect requirements,
prefer familiar tools when choices are close, and recommend a better approach when the
task warrants it. Explain consequential departures. The repository owns its tooling,
release process, and approval boundaries.

- **Engineering.** Use `quzzar-frontend` or `quzzar-backend` for the layer being changed.
  Use both for cross-layer work. Consult `rust-skills` for `unsafe` code, concurrency or
  performance tuning, and Rust code reviews.
  [Stack preferences](skills/quzzar-workplace/references/stack.md) cover Rust, React,
  Tauri, Bun, uv, Supabase, Langfuse, and alternatives.
- **Visual critique.** Use `quzzar-design` to evaluate the surface or develop an art
  direction. Feedback alone does not start a build.
- **New screens or major redesigns.** Add `quzzar-ui-ux-design`. Align on concept before
  drawing detailed states, build only approved scope when requested, and show rendered
  tradeoffs before visible consolidation. New components or states inside an established
  design system can go directly to `quzzar-frontend`.
- **Architecture.** Use `quzzar-system-design` for focused recommendations or a full
  design or audit. Use the simplest inspectable format (Mermaid, typed contracts, or
  `quzzar-flow` when interactive field-binding inspection helps).

Each skill carries its own references. Install the related skills you need together.
The collection works without a bootstrap skill, design plugin, or third-party launcher.

## Scope

These skills describe reusable roles and rules. Project-specific package names, directories,
queues, and commands belong in that repository's instructions and documentation.

## Changing or adding a skill

Each installable skill lives in `skills/<name>/SKILL.md`. Supporting references, scripts,
and assets stay inside that skill's folder so they travel with an individual installation.
See [the skill template](docs/skill-template.md) for frontmatter and trigger guidance.

When adding or removing a skill, update this catalog and the explicit `skills` list in
[the compatibility plugin manifest](.claude-plugin/plugin.json). Verify relative references
and any changed scripts, then exercise the skill in the target agent before release.

## Optional Claude Code plugins

Claude Code remains a supported installation target. Its compatibility packaging lives in
`.claude-plugin/`; it does not dictate the shared skill instructions. Engineering and
design skills are separated from optional video/motion skills so coding repos do not load
video-production skill frontmatter unnecessarily:

```bash
claude plugin marketplace add Quzzar/skills
# Core engineering, design, illustration, and Rust skills (8 skills)
claude plugin install quzzar-skills@quzzar
# Optional video and motion-design pack (9 skills)
claude plugin install quzzar-motion@quzzar
```

Plugin skills are namespaced, such as `quzzar-skills:quzzar-frontend`. Bump `version` in
[the plugin manifest](.claude-plugin/plugin.json) when releasing plugin changes, and keep
[the marketplace manifest](.claude-plugin/marketplace.json) aligned when adding or removing
motion skills.

## License

MIT
