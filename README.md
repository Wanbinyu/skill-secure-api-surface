# Secure API Surface

**English** | [中文](README.zh-CN.md)

<p align="center">
  <strong>Standalone Agent Skill</strong> · <code>secure-api-surface</code>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT" /></a>
  <a href="https://github.com/agentskills/agentskills"><img src="https://img.shields.io/badge/format-Agent%20Skills-111827" alt="Agent Skills" /></a>
</p>

Product-oriented HTTP API security review (object/function authz, oversharing, mass assignment). Use for public or authenticated APIs, "/api-secure", "BOLA", "BFLA", "IDOR", "API security review", or in Chinese "接口安全", "越权", "水平越权", "垂直越权", "过量数据暴露". Defensive findings only - not red-team exploits or binary audit workflows.

---

## Install (Claude Code)

```powershell
git clone https://github.com/Wanbinyu/skill-secure-api-surface.git
cd skill-secure-api-surface
.\scripts\install.ps1 -Claude
```

```bash
git clone https://github.com/Wanbinyu/skill-secure-api-surface.git
cd skill-secure-api-surface
chmod +x scripts/install.sh
./scripts/install.sh --claude
```

Claude skill id remains **`secure-api-surface`** (no `skill-` prefix):

`~/.claude/skills/secure-api-surface/`

Restart Claude Code after install.

### Plugin

```text
/plugin marketplace add Wanbinyu/skill-secure-api-surface
/plugin install secure-api-surface@secure-api-surface
/reload-plugins
```

---

## What this skill does

See [`SKILL.md`](SKILL.md) (same as `skills/secure-api-surface/SKILL.md`).

The YAML `description` at the top of `SKILL.md` holds triggers (often EN + ZH).

> **Note:** `SKILL.md` body is English so agents follow instructions reliably.  
> Human docs are bilingual: this file + [`README.zh-CN.md`](README.zh-CN.md).

---

## One skill = one project

This repo ships **only this skill**.  
Bulk install of related skills:

- Collection: [api-platform-skills](https://github.com/Wanbinyu/api-platform-skills)
- Catalog: [`CATALOG.md`](../CATALOG.md) / [`CATALOG.zh-CN.md`](../CATALOG.zh-CN.md) (local `G:\\skill\\solo`)

---

## Layout

```text
skill-secure-api-surface/   (GitHub)  or  solo/secure-api-surface/  (local)
  README.md              # English
  README.zh-CN.md        # Chinese
  SKILL.md
  skills/secure-api-surface/SKILL.md
  scripts/install.ps1
  .claude-plugin/
```

## License

MIT · [Wanbinyu](https://github.com/Wanbinyu)
