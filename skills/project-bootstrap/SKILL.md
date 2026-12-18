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

## Verify and report

Check filenames, links, internal consistency, and that cited commands are present in project sources. Run relevant existing checks only when safe and available; do not install software or perform network or destructive operations. Report files created or updated, evidence used, unresolved questions, and checks performed or skipped. Do not commit or publish without the user's instruction.
