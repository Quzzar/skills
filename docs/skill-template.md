# Writing a Quzzar skill

Create `skills/<name>/SKILL.md`. Keep the entry point short enough to use on every
matching task. Put conditional procedures, examples, or tool choices in the same skill's
`references/` directory. Link them where the decision arises. Omit unused sections.

```markdown
---
name: your-skill-name
description: Describe the capability and when to use it. Name a nearby exclusion if it prevents confusion.
---

# Skill title

Identify the outcome, the relevant inputs, and the requested stopping point.

## Requirements

Explain what must hold, what failure it prevents, and how to verify it.

## Preferred approach

Give a useful default, the reason for it, and the conditions that favor another choice.

## Verify

Exercise the important behavior. State what evidence supports completion and what
remains unverified.
```

## Discovery

Use a lowercase, hyphenated name matching the folder. Write a concise YAML description
that distinguishes the task before the body loads. Quote values containing a colon
followed by a space. For example, `Review hierarchy, readability, and layout when a user
asks why a dashboard feels crowded. Skip data-fetching changes.`

Keep shared guidance usable across hosts. Place host-specific metadata in its supported
location. Use relative links for bundled files. Document genuine dependencies and avoid
making optional tools prerequisites.

## Decisions

Carry the [workplace](../skills/quzzar-workplace/SKILL.md) distinction between requirements,
preferences, and judgment into specialist guidance. Keep each decision in one place.
An example, a tool list, or a fix for one past failure should not silently become a general
rule. Preserve real project constraints and approval boundaries. Put product-specific
commands and deployment details in the project.

## Release checks

- Match folder names, frontmatter, [catalog](../README.md), and the explicit
  [plugin skill list](../.claude-plugin/plugin.json). Bump the plugin version for a release.
- Validate frontmatter and resolve relative links from the files that contain them.
  Verify bundled resources work from a standalone copy. Exercise changed scripts.
- Try a realistic matching request, a nearby request that should stay out of scope,
  and a case where the default would conflict with the project. Check the agent's
  decisions and evidence. A structurally valid skill can still give poor guidance.
