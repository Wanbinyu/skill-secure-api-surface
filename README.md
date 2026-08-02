# Secure API Surface

**English** | [中文](README.zh-CN.md)

<p align="center"><strong>One skill. Install in 30 seconds. Use in Claude / Codex / Cursor.</strong></p>
<p align="center"><code>secure-api-surface</code> · MIT · Agent Skills format</p>

---

## Start here

### Install

```powershell
git clone https://github.com/Wanbinyu/skill-secure-api-surface.git
cd skill-secure-api-surface
.\scripts\install.ps1 -Claude
```

```bash
git clone https://github.com/Wanbinyu/skill-secure-api-surface.git
cd skill-secure-api-surface
chmod +x scripts/install.sh && ./scripts/install.sh --claude
```

→ `~/.claude/skills/secure-api-surface/` · **Restart Claude Code**

### Then say (examples)

- *Use the `secure-api-surface` skill on my current change.*
- Or any phrase matching the triggers in `SKILL.md` frontmatter (EN + ZH).

---

## What this skill is for

Product-oriented HTTP API security review (object/function authz, oversharing, mass assignment). Use for public or authenticated APIs, "/api-secure", "BOLA", "BFLA", "IDOR", "API security review", or in Chinese "接口安全", "越权", "水平越权", "垂直越权", "过量数据暴露". Defensive findings only - not red-team exploits or binary audit workflows.

Full workflow (steps, exit criteria, report template): **[`SKILL.md`](SKILL.md)**

> Human docs: EN + [中文](README.zh-CN.md).  
> `SKILL.md` body is English so agents execute consistently.

---

## One skill = one project

- This repo: **only** `secure-api-surface`
- Bulk packs: [api-platform-skills](https://github.com/Wanbinyu/api-platform-skills)
- All solo skills: https://github.com/Wanbinyu?tab=repositories&q=skill-

### Plugin

```text
/plugin marketplace add Wanbinyu/skill-secure-api-surface
/plugin install secure-api-surface@secure-api-surface
```

## License

MIT · [Wanbinyu](https://github.com/Wanbinyu)
