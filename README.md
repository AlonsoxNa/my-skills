# my-skills

Skills para agentes de código.

## Instalación

Copia cada carpeta a la ruta de tu agente:

| Archivo del repo | Claude Code | Codex | Gemini | Pi |
|---|---|---|---|---|
| `adversarial-review/` | `~/.claude/skills/` | `~/.agents/skills/` | `~/.gemini/config/skills/` | — |
| `unslop/` | `~/.claude/skills/` | `~/.agents/skills/` | `~/.gemini/config/skills/` | — |
| `agents/claude-code/adversarial-reviewer-a.md` | `~/.claude/agents/` | — | — | — |
| `agents/pi/adversarial-reviewer-a.md` | — | — | — | `~/.pi/agent/agents/` |

`adversarial-review` lee `../unslop/SKILL.md`, así que las dos skills deben quedar en la misma carpeta.

El revisor B (Gemini) se lanza con `delegate_task` de T3 Code y necesita el proveedor `antigravity`.
