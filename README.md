# Gemini Skill Saver

Antigravity plugin that cuts input, output, and tool-context tokens for backend work (Java Spring Boot, Java Quarkus, Go, Node.js, Python) while enforcing OWASP Top 10 checks, clean code, and human-grade documentation.

## What It Does

- **Crisp plain English replies:** Keeps natural grammar while removing greetings, hedging, recaps, and tool chatter.
- **Backend token discipline:** Strips framework stack frames (Spring, Quarkus, Go, Node, Python), caps container/test output, skips lockfiles and build directories, and stops edit-fail retry loops after 2 attempts.
- **Backend risk overrides:** Escalates to full clarity with risk callouts for DB migrations, auth/secrets/PII, breaking API changes, concurrency/transactions, and infra mutations.
- **OWASP Top 10 & clean code gate:** Checks A01–A10 security controls on created or modified code, avoids speculative abstractions, and bans AI-slop comments and filler documentation.
- **Low prompt overhead:** Exposes one skill with on-demand `references/` instead of loading multiple skill descriptions every turn.

## Files

```text
gemini-skill-saver/
├── plugin.json
├── README.md
├── rules/
│   └── AGENTS.md                                    # Always-on rule
└── skills/
    └── gemini-skill-saver/
        ├── SKILL.md                                 # Core guide
        └── references/
            └── backend-patterns.md                  # Stack commands, OWASP Top 10 & anti-slop checklists
```

## Install on Any PC

Clone into your global Antigravity plugins directory:

### Windows (PowerShell)
```powershell
git clone https://github.com/farizhasabii/gemini-skill-saver.git "$HOME\.gemini\config\plugins\gemini-skill-saver"
```

### macOS / Linux
```bash
git clone https://github.com/farizhasabii/gemini-skill-saver.git ~/.gemini/config/plugins/gemini-skill-saver
```

Antigravity discovers and enables the plugin on the next turn.

## Update

```bash
git -C ~/.gemini/config/plugins/gemini-skill-saver pull
```

## Disable

- Current session only: say `"stop skill saver"` or `"normal mode"`.
- Globally: toggle **Gemini Skill Saver** off in Antigravity Customizations.
