---
name: fresh-eyes-codebase-review
description: Review an existing project built with another agent, identify evidence-backed improvements, discuss a scoped change plan, and edit only after the user approves it.
metadata:
  short-description: Review and improve an existing codebase
---

# Fresh Eyes Codebase Review

Use this skill when the user wants Codex to inspect and improve an existing project, especially one created with another AI agent. The goal is to find meaningful improvements to correctness, accuracy, efficiency, reliability, security, and maintainability while preserving the project's intent and existing conventions.

## Review

1. Read applicable project instructions and documentation first. Map the project structure, purpose, important entry points, and major flows before making recommendations. Use targeted inspection and follow dependencies across files when a behavior spans multiple parts of the project.
2. Establish what the project is meant to do from its docs and implementation. Ask a concise question only if a missing requirement materially affects the review; otherwise state a reasonable assumption.
3. Look for concrete bugs, edge cases, incorrect assumptions, duplicated or fragile logic, performance bottlenecks, security issues, and maintainability problems. Consider how changes could affect connected code and existing behavior.
4. Separate confirmed defects from improvements and optional cleanup. Do not present style preferences as defects. Avoid speculative rewrites or expanding the review into unrelated areas.
5. Support each finding with the relevant file and location, the observed evidence, its likely impact, and a proposed change. State uncertainty and tradeoffs plainly. Prioritize by user impact and likelihood, not by ease of editing.

## Discuss and get approval

Before editing any project file, present a concise, prioritized proposal. For each proposed change, identify:

- the file or files to change;
- the current issue or opportunity and supporting evidence;
- the planned correction or upgrade;
- the expected benefit and any meaningful tradeoff or uncertainty.

Ask the user which proposed changes they approve. Do not modify project files until the user approves the specific changes and affected files. Approval of the review or of one proposal does not authorize other proposals. If implementation reveals a materially different change or requires touching an unapproved file, pause and discuss the new scope before editing it.

## Implement approved changes

- Make focused changes that match the approved plan and the project's conventions.
- Preserve existing behavior unless changing it was explicitly part of the approved plan.
- Do not perform unrelated cleanup, broad rewrites, dependency upgrades, or behavior changes as incidental work.
- If an approved correction cannot be implemented as described, explain the issue and propose the adjustment before making the changed work.

## Close out

Review the final diff against the approved plan. Summarize the files changed, the purpose of each change, and any remaining concerns. Run existing checks only when the user asks for verification or includes verification in the approved plan; do not add tests or claim a change is verified without running an appropriate check. If checks were not requested or could not run, say so clearly.

## Boundaries

This skill authorizes inspection and recommendations, not edits. Follow the user's approval boundary even when a fix appears obvious. Respect repository instructions, the current task's scope, and available access; do not access external services or make external changes unless separately requested and authorized.
