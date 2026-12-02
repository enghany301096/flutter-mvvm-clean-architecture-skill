# Flutter MVVM + Clean Architecture — Agent Skill

A practical [Agent Skill](https://agentskills.io) for building and reviewing Flutter apps with feature-first MVVM and Clean Architecture.

Works with **Claude Code**, **Cursor**, **Codex**, **Gemini CLI**, **GitHub Copilot**, **OpenCode**, and other agents that follow the Agent Skills spec.

## Install (recommended)

Requires [Node.js](https://nodejs.org/) 22.20+.

From your Flutter project (or any repo where you want the skill available):

```bash
npx skills add enghany301096/flutter-mvvm-clean-architecture-skill \
  --skill flutter-mvvm-clean-architecture \
  -a claude-code -a cursor -a codex \
  -y
```

### Common variants

```bash
# Claude Code only (project)
npx skills add enghany301096/flutter-mvvm-clean-architecture-skill \
  --skill flutter-mvvm-clean-architecture -a claude-code -y

# Cursor only (project)
npx skills add enghany301096/flutter-mvvm-clean-architecture-skill \
  --skill flutter-mvvm-clean-architecture -a cursor -y

# All detected / supported agents
npx skills add enghany301096/flutter-mvvm-clean-architecture-skill \
  --skill flutter-mvvm-clean-architecture -a '*' -y

# Global install (available across all projects on this machine)
npx skills add enghany301096/flutter-mvvm-clean-architecture-skill \
  --skill flutter-mvvm-clean-architecture -g -a claude-code -a cursor -a codex -y
```

Browse more skills at [skills.sh](https://skills.sh/).

## Manual install / import

Copy the skill folder (the directory that contains `SKILL.md`) into your agent’s skills path.

Source folder in this repo:

```text
.claude/skills/flutter-mvvm-clean-architecture/
```

### Claude Code

| Scope | Path |
|-------|------|
| Project | `.claude/skills/flutter-mvvm-clean-architecture/` |
| Global | `~/.claude/skills/flutter-mvvm-clean-architecture/` |

```bash
# Project
mkdir -p .claude/skills
cp -R .claude/skills/flutter-mvvm-clean-architecture \
  your_flutter_app/.claude/skills/

# Global
mkdir -p ~/.claude/skills
cp -R .claude/skills/flutter-mvvm-clean-architecture ~/.claude/skills/
```

### Cursor

| Scope | Path |
|-------|------|
| Project | `.agents/skills/flutter-mvvm-clean-architecture/` |
| Global | `~/.cursor/skills/flutter-mvvm-clean-architecture/` |

```bash
# Project
mkdir -p .agents/skills
cp -R .claude/skills/flutter-mvvm-clean-architecture \
  your_flutter_app/.agents/skills/

# Global
mkdir -p ~/.cursor/skills
cp -R .claude/skills/flutter-mvvm-clean-architecture ~/.cursor/skills/
```

### Codex / Cline / Warp / Pi / Zed (shared `.agents` path)

| Scope | Path |
|-------|------|
| Project | `.agents/skills/flutter-mvvm-clean-architecture/` |
| Global | `~/.agents/skills/flutter-mvvm-clean-architecture/` |

```bash
mkdir -p .agents/skills   # or ~/.agents/skills for global
cp -R .claude/skills/flutter-mvvm-clean-architecture .agents/skills/
```

### Other popular agents

| Agent | Project path | Global path |
|-------|--------------|-------------|
| Gemini CLI | `.agents/skills/` | `~/.gemini/skills/` |
| GitHub Copilot | `.agents/skills/` | `~/.copilot/skills/` |
| OpenCode | `.agents/skills/` | `~/.config/opencode/skills/` |
| Windsurf | `.windsurf/skills/` | `~/.codeium/windsurf/skills/` |
| Continue | `.continue/skills/` | `~/.continue/skills/` |
| Roo Code | `.roo/skills/` | `~/.roo/skills/` |
| Amp / Replit | `.agents/skills/` | `~/.config/agents/skills/` |

Full agent path table: [vercel-labs/skills — agents.md](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

After a manual copy, restart the agent / IDE session so it rescans skills.

## Use / import in chat

Ask the agent to apply the skill explicitly, or rely on auto-matching from the skill description.

Examples:

> Use the `flutter-mvvm-clean-architecture` skill to review this feature and propose a safe incremental refactor.

> Follow the flutter-mvvm-clean-architecture skill to add a products feature with Cubit, repository, and clean layers.

> Apply flutter-mvvm-clean-architecture when organizing this Flutter module.

Some agents also support slash-style invocation (for example `/flutter-mvvm-clean-architecture` in Claude Code / Cursor, or `$flutter-mvvm-clean-architecture` in Codex).

## What’s inside

```text
flutter-mvvm-clean-architecture/
  SKILL.md
  README.md
  examples/
    feature-example.md
  references/
    architecture-rules.md
    folder-structure.md
    refactoring-checklist.md
    solid-principles.md
```

## Principles

- Feature-first organization
- MVVM with the project’s existing state-management solution
- Clean Architecture dependency boundaries
- SOLID applied pragmatically
- Dependency injection and testability
- Incremental, compatibility-preserving refactoring

## Compatibility

The skill is framework- and state-management-agnostic. It instructs the agent to inspect the project first and preserve established conventions rather than forcing a package migration.

## License

MIT — see [LICENSE](LICENSE).
