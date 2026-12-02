# bazz-claude-skills

Zentrale Skill-Bibliothek für Claude Code. Jeder Ordner unter `skills/` enthält eine `SKILL.md`.
Ein Setup-Script der Cloud-Umgebung kopiert sie bei jeder neuen Session nach `~/.claude/skills/`.
Dieses Repo ist öffentlich: keine Zugangsdaten oder Vertrauliches ablegen.

## Enthalten
- `skill-creator`, `mcp-builder` – aus https://github.com/anthropics/skills
- `gamedev-router` + Unreal-, Disziplin- und Workflow-Skills (28 Ordner) – aus
  https://github.com/gamedev-skills/awesome-gamedev-agent-skills (Apache-2.0, siehe `THIRD_PARTY/`)

## Nicht hier, sondern per Plugin im Setup-Script
- Superpowers (`obra/superpowers`), weil es einen SessionStart-Hook braucht.

Neue Skills: Ordner `skills/<name>/SKILL.md` anlegen und committen.
