# Gemini Skill Saver

An Antigravity-native plugin that reduces input, output, and tool-context token usage while keeping natural plain English and exact technical details.

## What's Included

- `rules/AGENTS.md` — Always-on rule active automatically when the plugin is enabled.
- `skills/gemini-skill-saver/SKILL.md` — Detailed on-demand skill reference.
- `plugin.json` — Antigravity plugin manifest.

## Install on Any PC

Clone directly into your global Antigravity plugins directory:

### Windows (PowerShell)
```powershell
git clone https://github.com/farizhasabii/gemini-skill-saver.git "$HOME\.gemini\config\plugins\gemini-skill-saver"
```

### macOS / Linux
```bash
git clone https://github.com/farizhasabii/gemini-skill-saver.git ~/.gemini/config/plugins/gemini-skill-saver
```

Antigravity automatically discovers and enables the plugin on the next turn.

## Update on Any PC

```bash
git -C ~/.gemini/config/plugins/gemini-skill-saver pull
```

## Disable Temporarily

- For one chat session: say `"stop skill saver"` or `"normal mode"`.
- Globally: toggle **Gemini Skill Saver** off in Antigravity Customizations.
