# 🎯 Tab Intention Capture

> You opened Chrome to check one thing. 20 minutes later you're on Twitter. Capture your intent BEFORE you switch.

---

## What This Is

Context switching trap:
1. Open Chrome to "check one thing"
2. See notification
3. Click it
4. 20 minutes later: "What was I doing?"

The intention gets lost at step 1. This skill captures it before you switch.

---

## When to Use

- Before opening browser/app with a purpose
- "Wait, why did I open this?"
- Start of a focus block
- When you keep drifting

---

## Installation

```
Add to your agent skills: https://github.com/mcltyl/tab-intention-skills
```

### Claude Code / Codex CLI
```bash
claude mcp add --scope user tab-intention-skills https://github.com/mcltyl/tab-intention-skills
```

---

## Compatible With

![Claude Code](https://img.shields.io/badge/Claude%20Code-compatible-blue)
![Codex CLI](https://img.shields.io/badge/Codex%20CLI-compatible-green)
![OpenClaw](https://img.shields.io/badge/OpenClaw-compatible-purple)

---

## The Method

### Before Switching

> "I'm opening [app] to [specific task]. When done, I will [next action]."

### During (Drift Check)

> "What was your original intention? Are you still doing that?"

### The 10-Second Rule

If you can't remember why you opened something within 10 seconds, close it.

---

## Common Patterns

| Pattern | What's Happening |
|---------|-----------------|
| "Quick check" spiral | Never quick. Schedule it. |
| Notification hijack | One leads to another. Turn them off. |
| Tab accumulation | 47 tabs, none read. Bookmark or read now. |
| Research rabbit hole | Tangentially useful but not what you sat down to do. |

---

## Related Skills

- [What Did I Do This Week](https://github.com/mcltyl/what-did-i-do-this-week-skills) — Review what you actually did
- [Escape the Scroll](https://github.com/mcltyl/escape-the-scroll-skills) — Late-night variant

---

## 👤 Author

**Marcel Lin (mcltyl)**

- LinkedIn: [tingyulintyl](https://www.linkedin.com/in/tingyulintyl)
- GitHub: [@mcltyl](https://github.com/mcltyl)

---

## ☕ Support

[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20Me%20A%20Coffee-support-yellow?style=flat&logo=buy-me-a-coffee)](https://buymeacoffee.com/mclty)

---

## 🔗 More Skills

See all skills at [mcltyl.github.io](https://mcltyl.github.io) or [Skill Vault](https://github.com/mcltyl/skill-vault)

---

## License

MIT
