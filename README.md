# Prompt Engineering

Reusable, production-grade prompts for working with **AI coding agents** — Claude Code, OpenAI Codex CLI, Cursor and similar tools.

![Type](https://img.shields.io/badge/type-prompt%20templates-purple)
![Agents](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Codex%20CLI%20%7C%20Cursor-blue)
![License](https://img.shields.io/badge/license-MIT-green)

## What's inside

| File | Description |
|---|---|
| [`ai-coding-agent-master-prompt-template.md`](ai-coding-agent-master-prompt-template.md) | **Master operating instructions** for an AI coding agent: role, project context, engineering principles (security, OWASP Top 10:2025, testing), required workflow, communication protocol, output format, Definition of Done and a per-task brief. |
| [`docs/filling-guide-fa.md`](docs/filling-guide-fa.md) | Persian guide to filling in Section 2 (Project Context) and Section 8 (Current Task), with web-app and Android examples and two complete copy-ready samples. |
| [`docs/ai-coding-agent-master-prompt-template.pdf`](docs/ai-coding-agent-master-prompt-template.pdf) | Printable PDF of the master template. |

## Template structure

1. Role & Prime Directive
2. Project Context *(fill in per project)*
3. Non-Negotiable Engineering Principles
4. Required Workflow for Every Task
5. Communication Protocol
6. Output Format
7. Definition of Done
8. Current Task *(fill in every time)*

Sections 1 and 3–7 are the reusable quality backbone; only Sections 2 and 8 change per project and per task.

## How to use

1. Copy `ai-coding-agent-master-prompt-template.md` into the root of your repository:
   - **Claude Code:** save it as `CLAUDE.md`.
   - **OpenAI Codex CLI / Cursor / other agents:** save it as `AGENTS.md`.
   - Tool without a memory file? Paste it as the first (system) message of the session.
2. Fill in every `[ ]` field in **Section 2** once per project.
3. Fill in **Section 8** for each new task (goal, acceptance criteria, out of scope).
4. Keep it alive: prune rules that stop being true and mark the rule you see broken most often as **IMPORTANT**.

## Example: Section 8 (Current Task)

```markdown
- Goal: Add a "forgot password" flow.
- Acceptance criteria: unit tests for token generation/expiry; integration test
  covering email → reset → login; only a hash of the token is stored.
- Out of scope: SMS-based reset; social-login accounts.
```

---

<div dir="rtl">

## معرفی (فارسی)

این مخزن قالب‌های پرامپت حرفه‌ای و قابل‌استفاده مجدد برای کار با **عامل‌های هوش مصنوعی برنامه‌نویسی** (Claude Code، Codex CLI، Cursor و مشابه) است.

- **قالب اصلی** (`ai-coding-agent-master-prompt-template.md`): دستورالعمل کامل نقش، اصول مهندسی، امنیت، روند کار و معیار «انجام‌شده» برای عامل.
- **راهنمای فارسی تکمیل قالب** (`docs/filling-guide-fa.md`): توضیح هر فیلد بخش ۲ و ۸ با مثال وب و اندروید و دو نمونه کامل آماده کپی.

**روش استفاده:** فایل قالب را با نام `CLAUDE.md` (برای Claude Code) یا `AGENTS.md` (برای Codex و Cursor) در ریشه پروژه بگذارید، بخش ۲ را یک‌بار و بخش ۸ را برای هر کار جدید پر کنید.

</div>

## License

[MIT](LICENSE) © 2026 Hossein Sartip
