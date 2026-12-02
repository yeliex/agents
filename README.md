# agents
Personal AI Agents and Skills

## Install in Codex

```sh
codex plugin marketplace add yeliex/agents
codex plugin add agents@yeliex-agents
```

To install from a local checkout, run `codex plugin marketplace add .` from the repository root, then run the same plugin install command.

After installation, use the Codex `$` picker to select `agents:git-clean`, `agents:initial-project`, or `agents:scene-icon`.

## Skills

- [git-clean](skills/git-clean/SKILL.md) — Clean up leftover Git branches and stale tracking refs.
- [initial-project](skills/initial-project/SKILL.md) — Scaffold Node services, Vite and Next.js apps, and npm packages.
- [scene-icon](skills/scene-icon/SKILL.md) — Create hand-drawn scene illustration icons with artwork refinement, coordinated variants, and iOS export validation.

To install a skill on its own, link or copy its complete directory into your host's skills directory, then invoke it by name, such as `$scene-icon`.
