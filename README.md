# Fresh Eyes Codebase Review

A Codex skill for reviewing an existing project with a fresh perspective, surfacing evidence-backed improvements, and discussing a scoped plan before changing files.

## What it does

- Maps the project's purpose, structure, and important flows before recommending changes.
- Separates confirmed defects from improvements and optional cleanup.
- Explains findings with affected files, evidence, expected benefit, and tradeoffs.
- Waits for approval of specific changes and files before editing.
- Keeps implementation focused on the approved plan and reports verification clearly.

## Install

Copy this repository's `SKILL.md` into a skill folder named `fresh-eyes-codebase-review` under your Codex skills directory. For a user-level install, the destination is typically:

```text
~/.codex/skills/fresh-eyes-codebase-review/SKILL.md
```

Then invoke it in a Codex conversation with `$fresh-eyes-codebase-review`.

## License

MIT. See [LICENSE](LICENSE).
