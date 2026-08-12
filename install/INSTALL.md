# 安装指南 / Installation Guide

TOA 询问法可以安装到几乎所有主流AI工具。按你的工具选择一种方式即可。

## 方式一：标准 Skill 包（推荐，兼容性最广）

把本仓库根目录当作一个标准 Agent Skill 包，整体复制到工具的 skills 目录：

```bash
# 克隆（或下载zip后解压）
git clone https://github.com/tri-chinaroot/toa-questioning.git

# 复制为skill包（以 Claude Code 为例）
mkdir -p ~/.claude/skills
cp -r toa-questioning ~/.claude/skills/toa-questioning
```

之后在任意对话中说出 **"用TOA询问法"** 或 **"TOA"** 即可触发。

## 各工具安装对照表

| 工具 | 安装方式 |
|---|---|
| **Claude Code** | 复制整个仓库到 `~/.claude/skills/toa-questioning/`（Agent Skills 标准格式） |
| **Codex (OpenAI)** | 复制整个仓库到 `~/.codex/skills/toa-questioning/`，或复制 `AGENTS.md` 到项目根目录 |
| **Cursor** | 复制 `install/cursorrules.example` 到项目根目录并改名为 `.cursorrules` |
| **Codebuddy (腾讯)** | 复制 `install/CODEBUDDY.md` 到项目根目录 |
| **Workbuddy** | 复制 `install/WORKBUDDY.md` 到项目根目录 |
| **GitHub Copilot / 其他支持AGENTS的工具** | 复制 `AGENTS.md` 到项目根目录 |
| **任何工具（万能方式）** | 在工具的自定义指令/系统提示中粘贴 [SKILL.md](../SKILL.md) 的核心规则，或直接用一句："当我说'用TOA询问法'时，每次只问一个问题，收到回答后再继续，最多1次追问+1次澄清，结束保存记录TOA-项目名-时间.md" |

## 验证是否安装成功

对AI说：**"用TOA询问法"**。

- ✅ 正确响应：AI 先告知题量（如"共5题，还剩5题"），然后只问第1题并等待你回答；
- ❌ 错误响应：AI 一次性列出所有问题，或直接开始干活不问问题。

## 记录文件

访谈结束后，AI 应生成 `TOA-项目名-YYYYMMDD-HHmmss.md` 记录文件（模板见 `templates/`）。
