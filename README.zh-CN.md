# Secure API Surface

[English](README.md) | **中文**

<p align="center"><strong>一个 skill · 30 秒安装 · 用于 Claude / Codex / Cursor</strong></p>
<p align="center"><code>secure-api-surface</code> · MIT · Agent Skills 格式</p>

---

## 先从这里开始

### 安装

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

→ `~/.claude/skills/secure-api-surface/` · **请重启 Claude Code**

### 然后可以直接说

- 「用 `secure-api-surface` skill 处理我当前的改动」
- 或匹配 `SKILL.md` 顶部 `description` 里的中英文触发词

---

## 这个 skill 解决什么

Product-oriented HTTP API security review (object/function authz, oversharing, mass assignment). Use for public or authenticated APIs, "/api-secure", "BOLA", "BFLA", "IDOR", "API security review", or in Chinese "接口安全", "越权", "水平越权", "垂直越权", "过量数据暴露". Defensive findings only - not red-team exploits or binary audit workflows.

完整流程（步骤、完成标准、报告模板）见：**[`SKILL.md`](SKILL.md)**

> 给人看的文档：本页中文 + [English](README.md)。  
> `SKILL.md` 正文以英文为主，方便 agent 稳定执行。

---

## 一个 skill = 一个项目

- 本仓库：**仅** `secure-api-surface`
- 整包装：[api-platform-skills](https://github.com/Wanbinyu/api-platform-skills)
- 全部独立 skill：https://github.com/Wanbinyu?tab=repositories&q=skill-

### 插件

```text
/plugin marketplace add Wanbinyu/skill-secure-api-surface
/plugin install secure-api-surface@secure-api-surface
```

## 许可证

MIT · [Wanbinyu](https://github.com/Wanbinyu)
