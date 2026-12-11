> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/claude-md-doctor)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/claude-md-doctor/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 🩺 claude-md-doctor

**Lint CLAUDE.md and AGENTS.md for token cost, dead paths, duplicates, contradictions and fluff, then rewrite it tighter. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/claude-md-doctor)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/claude-md-doctor?style=social)](https://github.com/milad-ahmd/claude-md-doctor)
![Category](https://img.shields.io/badge/category-Agent%20Productivity-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/claude-md-doctor/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- claude-md-doctor
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/claude-md-doctor /tmp/claude-md-doctor
mkdir -p ~/.claude/skills && cp -r /tmp/claude-md-doctor/skills/claude-md-doctor ~/.claude/skills/
```

**Per project:** copy `skills/claude-md-doctor` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/claude-md-doctor/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Audit my CLAUDE.md
Why is my AGENTS.md so long
```

The full workflow, rules and output format are in [`SKILL.md`](skills/claude-md-doctor/SKILL.md).

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
