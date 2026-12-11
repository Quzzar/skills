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
| [`quzzar-ui-ux-design`](skills/quzzar-ui-ux-design/SKILL.md) | Section concepts, detailed walkthroughs, independent coverage checks, faithful implementation, and visible consolidation decisions. |
| [`quzzar-backend`](skills/quzzar-backend/SKILL.md) | Contracts, permissions, storage invariants, migrations, workers, secrets, and model observability. |
| [`quzzar-system-design`](skills/quzzar-system-design/SKILL.md) | Architecture advice, data-flow diagrams, honest audits, design iteration, planning, and independent verification. |
| [`rust-skills`](skills/rust-skills/SKILL.md) | Bundled Rust rule collection used in Spellwake, with task-specific guidance and a portable compiler/check workflow. |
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
  Use both for cross-layer work. For Rust work, read `rust-skills` and the relevant rules.
  [Stack preferences](skills/quzzar-workplace/references/stack.md) cover Rust, React,
  Tauri, Bun, uv, Supabase, Langfuse, and alternatives.
- **Visual critique.** Use `quzzar-design` to evaluate the surface or develop an art
  direction. Feedback alone does not start a build.
- **New or redesigned UI.** Add `quzzar-ui-ux-design`. Approve the concept and detailed
  walkthrough for each section, then verify the connected journey. Build only approved
  scope when requested. Show rendered tradeoffs before visible consolidation. The full
  workflow uses image generation, browser inspection, and independent reviewers.
- **Architecture.** Use `quzzar-system-design` for focused recommendations or a full
  design or audit. Prefer quzzar-flow for inspectable contracts and diagrams.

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

## Optional Claude Code plugin

Claude Code remains a supported installation target. Its compatibility packaging lives in
`.claude-plugin/`; it does not dictate the shared skill instructions. All seventeen skills
can be installed together:

```bash
claude plugin marketplace add Quzzar/skills
claude plugin install quzzar-skills@quzzar
```

Plugin skills are namespaced, such as `quzzar-skills:quzzar-frontend`. Bump `version` in
[the plugin manifest](.claude-plugin/plugin.json) when releasing plugin changes.

## License

MIT
