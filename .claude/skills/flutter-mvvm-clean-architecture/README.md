# Flutter MVVM + Clean Architecture — Agent Skill

A practical [Agent Skill](https://agentskills.io) for building and reviewing Flutter apps with feature-first MVVM and Clean Architecture.

Works with **Claude Code**, **Cursor**, **Codex**, **Gemini CLI**, **GitHub Copilot**, **OpenCode**, and other agents that follow the Agent Skills spec.

For the full install guide, see the [repository README](https://github.com/enghany301096/flutter-mvvm-clean-architecture-skill).

## Install (recommended)

```bash
npx skills add enghany301096/flutter-mvvm-clean-architecture-skill \
  --skill flutter-mvvm-clean-architecture \
  -a claude-code -a cursor -a codex \
  -y
```

Add `-g` for a global (user-level) install. Use `-a '*'` to target all supported agents.

## Manual install

Copy this folder into your agent’s skills directory:

| Agent | Project | Global |
|-------|---------|--------|
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |
| Cursor | `.agents/skills/` | `~/.cursor/skills/` |
| Codex / Cline / Warp / Pi / Zed | `.agents/skills/` | `~/.agents/skills/` |
| Gemini CLI | `.agents/skills/` | `~/.gemini/skills/` |
| GitHub Copilot | `.agents/skills/` | `~/.copilot/skills/` |
| OpenCode | `.agents/skills/` | `~/.config/opencode/skills/` |

Example for Claude Code in a Flutter project:

```text
your_flutter_app/
  .claude/
    skills/
      flutter-mvvm-clean-architecture/
        SKILL.md
        references/
        examples/
```

## Use

> Use the `flutter-mvvm-clean-architecture` skill to review this feature and propose a safe incremental refactor.

## Principles

- Feature-first organization
- MVVM with the project's existing state-management solution
- Clean Architecture dependency boundaries
- SOLID applied pragmatically
- Dependency injection and testability
- Incremental, compatibility-preserving refactoring

See `SKILL.md` for the full instructions and the `references/` directory for detailed guidance.

## Compatibility

The skill is framework- and state-management-agnostic. It instructs the agent to inspect the project first and preserve established conventions rather than forcing a package migration.
