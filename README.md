# Gemini Skill Saver

Antigravity plugin that cuts input, output, and tool-context tokens for backend work (Java Spring Boot, Java Quarkus, Go, Node.js, Python) while enforcing OWASP Top 10 checks, clean zero-slop code/docs, and disciplined engineering workflows.

## What It Does

- **Compact always-on rule (~340–390 tokens):** Crisp plain English replies, diff-first snippets, bounded reads/logs, anti-thrash 2-attempt cap, OWASP Top 10 gate, and anti-AI-slop standards.
- **Focused progressive disclosure:** Splits stack commands, OWASP/clean-code checklists, and output templates into three small on-demand reference files instead of one large file.
- **Backend risk overrides:** Escalates to full clarity with risk callouts for DB migrations, auth/secrets/PII, breaking API changes, concurrency/transactions, and infra mutations.
- **Bundled engineering workflow skills:** Includes `investigate-first`, `lean-build`, `migration`, `safe-refactor`, `surgical-patch`, and `verify-and-stop` so they sync across machines with one clone.

## Files

```text
gemini-skill-saver/
├── plugin.json
├── README.md
├── rules/
│   └── AGENTS.md                          # Always-on compact rule
└── skills/
    ├── gemini-skill-saver/
    │   ├── SKILL.md                       # Core router
    │   └── references/
    │       ├── stack-commands.md          # Spring Boot, Quarkus, Go, Node, Python commands & log rules
    │       ├── owasp-clean-code.md        # OWASP Top 10 A01–A10, clean code & anti-slop checklists
    │       └── output-templates.md        # Triage, diff review & API templates
    ├── investigate-first/SKILL.md
    ├── lean-build/SKILL.md
    ├── migration/SKILL.md
    ├── safe-refactor/SKILL.md
    ├── surgical-patch/SKILL.md
    └── verify-and-stop/SKILL.md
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

## Modes & Disable

- Switch reply depth in-session: `"strict mode"`, `"deep mode"`, or `"stop skill saver"` / `"normal mode"`.
- Disable globally: toggle **Gemini Skill Saver** off in Antigravity Customizations.
