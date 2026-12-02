# bazz-claude-skills

Zentrale Skill-Bibliothek für Claude Code. Jeder Ordner unter `skills/` enthält eine `SKILL.md`.
Ein Setup-Script der Cloud-Umgebung kopiert sie bei jeder neuen Session nach `~/.claude/skills/`.
Dieses Repo ist öffentlich: keine Zugangsdaten oder Vertrauliches ablegen.

## Enthalten
- `skill-creator`, `mcp-builder` – aus https://github.com/anthropics/skills
- `gamedev-router` + Unreal-, Disziplin- und Workflow-Skills (28 Ordner) – aus
  https://github.com/gamedev-skills/awesome-gamedev-agent-skills (Apache-2.0, siehe `THIRD_PARTY/`)

- 12 Skills aus https://github.com/mattpocock/skills (MIT, siehe `THIRD_PARTY/`): grill-me, grilling, handoff, teach,
  wait-what, writing-for-agents, retro, research, prototype, improve-codebase-architecture, codebase-design, domain-modeling

- `gamemaker-expert` aus https://github.com/leihaht/gamemaker-skills (MIT)
- 4 Audio-Plugin-Validierungs-Skills (validate-vst3, validate-pluginval, validate-vst3-editorhost, validate-clap)
  aus https://github.com/iPlug3/audio-plugin-dev-skills (MIT)
- 10 Compose-/Kotlin-Skills aus https://github.com/chrisbanes/skills (Apache-2.0)

- `webapp-testing` aus https://github.com/anthropics/skills (Playwright-Tests für lokale Web-UIs)
- `testing-setup` aus https://github.com/android/skills (Google, Apache-2.0, Android-Teststrategie)

- `log-triage` (eigener Skill): lange Build-/Test-Ausgaben in Datei speichern, Exitcode behalten, nur Fehlerstellen lesen

## Nicht hier, sondern per Plugin im Setup-Script
- Superpowers (`obra/superpowers`), weil es einen SessionStart-Hook braucht.

Neue Skills: Ordner `skills/<name>/SKILL.md` anlegen und committen.
