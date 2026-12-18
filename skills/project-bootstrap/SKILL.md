---
name: project-bootstrap
description: Prepare or refresh project-specific agent instructions, design documentation, and contribution conventions in one pass.
---

# Project bootstrap

Use this skill when asked to prepare these project documents together. Work in the current project root and adapt to the project rather than copying generic claims.

## Inspect first

Examine the repository structure, README, existing instructions and docs, manifests, configuration, and relevant recent commit messages. Identify the stack, verified development and test commands, architecture, design system, and contribution practices. Do not read or copy secrets, credentials, private data, or environment values.

Distinguish facts supported by the repository from unknowns. If a critical decision is ambiguous, ask the user; otherwise mark it as a question or TODO rather than inventing a rule.

## Prepare the documents

Create missing files and make focused, non-conflicting updates to existing ones. Preserve substantive content and project-specific decisions; do not replace or truncate existing files. Follow the project's language and link to existing sources of truth instead of duplicating them.

- AGENTS.md: project overview, repository map, confirmed setup and verification commands, working conventions, and boundaries for AI agents.
- CLAUDE.md: concise Claude Code guidance and references to shared project instructions; add only tool-specific details supported by the project.
- DESIGN.md: documented architecture and, for a UI project, existing design principles, components, tokens, accessibility, and responsive behavior. Clearly mark missing design decisions as open questions.
- CONTRIBUTING.md: documented contribution and commit conventions, review flow, and checks. Infer only patterns supported by existing docs or history; do not present a guess as policy.

Keep the documents useful and concise. Do not invent dependencies, commands, branch protections, review requirements, release processes, or design values. Do not change code, CI, hooks, permissions, or settings as part of this skill unless the user separately requests it.

## Adapt each document

Use the following as prompts, not mandated boilerplate. Include only what applies and is supported; link to the source of each project-specific fact and mark unresolved decisions as open.

**AGENTS.md:** Describe the project purpose, important paths and applicable instruction scopes; list only confirmed setup, test and build commands and project boundaries. Link to more specific instructions where they exist.

**CLAUDE.md:** Point to shared project instructions explicitly rather than assuming they are loaded. Add concise, applicable guidance: surface material assumptions, make focused changes, preserve unrelated work and define checks for the task. Keep tool-specific details grounded in the project.

**DESIGN.md:** For architecture, record decisions and their source. For a UI, describe the existing visual direction, colors, typography, spacing, components and states, responsive behavior, motion and accessibility where evidence exists. Do not import another brand's tokens as this project's defaults.

**CONTRIBUTING.md:** Document confirmed setup and checks, contribution and commit conventions, and review flow. Treat examples from history as observations, not mandatory policy, unless documented as such.

## Reference material

These starred projects informed the checklist, not the target project's facts. Consult them as examples only; do not automatically install or execute them. Check applicable licenses before copying material.

[Karpathy-inspired guidelines](https://github.com/multica-ai/andrej-karpathy-skills) — concise behavior and verification guidance.

[Awesome DESIGN.md](https://github.com/VoltAgent/awesome-design-md) — examples of describing visual systems; select design decisions from the target project's evidence.

[Harness Starter](https://github.com/k1ein-chen/Harness-Starter) — an example of keeping instructions concise and using project checks for enforceable constraints.

## Verify and report

Check filenames, links, internal consistency, and that cited commands are present in project sources. Run relevant existing checks only when safe and available; do not install software or perform network or destructive operations. Report files created or updated, evidence used, unresolved questions, and checks performed or skipped. Do not commit or publish without the user's instruction.
