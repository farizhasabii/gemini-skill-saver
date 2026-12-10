# Gemini Skill Saver

An Antigravity-native plugin that reduces input, output, and tool-context token usage for backend developers (Java Spring Boot, Java Quarkus, Go, Node.js, Python) while keeping crisp plain English and exact technical details.

## Why It Improves on Caveman

- **Crisp plain English instead of broken grammar:** Keeps natural grammar and full readability while cutting ceremony, filler, recaps, and tool chatter.
- **Targets the real backend token sinks:** Strips noisy framework stack traces (Spring/Quarkus/Node/Go/Python), bounds container/test logs, skips lockfiles/build artifacts, and prevents multi-turn edit-fail retry loops.
- **Backend safety overrides:** Automatically switches to full clarity with explicit risk callouts for DB migrations, auth/secrets/PII, breaking API changes, concurrency/transactions, and infra mutations.
- **Minimal prompt overhead:** Ships one skill with on-demand `references/` (progressive disclosure) instead of 9+ skill entries injected into every turn.

## What's Included

```text
gemini-skill-saver/
├── plugin.json
├── README.md
├── rules/
│   └── AGENTS.md                                    # Always-on compact rule
└── skills/
    └── gemini-skill-saver/
        ├── SKILL.md                                 # On-demand core guide
        └── references/
            └── backend-patterns.md                  # Stack commands, log rules & templates
```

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
