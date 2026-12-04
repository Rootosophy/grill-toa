# 安装指南 / Installation Guide

grill-toa 可以安装到几乎所有主流 AI 工具。按你的工具选一种方式即可。

## 方式一：标准 Skill 包（推荐，兼容性最广）

把本仓库根目录当作一个标准 Agent Skill 包，整体复制到工具的 skills 目录：

```bash
git clone https://github.com/Rootosophy/grill-toa.git
mkdir -p ~/.claude/skills
cp -r grill-toa ~/.claude/skills/grill-toa
```

之后在任意对话中说出 **"grill-toa"** 即可触发。

## 各工具安装对照表

| 工具 | 安装方式 |
|---|---|
| **Claude Code** | 复制整个仓库到 `~/.claude/skills/grill-toa/`（Agent Skills 标准格式） |
| **Codex (OpenAI)** | 复制整个仓库到 `~/.codex/skills/grill-toa/`，或复制 `AGENTS.md` 到项目根目录 |
| **Cursor** | 复制 `install/cursorrules.example` 到项目根目录并改名为 `.cursorrules` |
| **Codebuddy (腾讯)** | 复制 `install/CODEBUDDY.md` 到项目根目录 |
| **Workbuddy** | 复制 `install/WORKBUDDY.md` 到项目根目录 |
| **GitHub Copilot / 其他支持 AGENTS 的工具** | 复制 `AGENTS.md` 到项目根目录 |
| **任何工具（万能方式）** | 在系统提示里粘贴一句："当我说 grill-toa 时，先生成问题树让我确认，再一题一题问、每题必答，答案连同你的理解即时存成 Markdown，最后一行写 #grill-toa got all answers." |

## 验证是否安装成功

对 AI 说：**"grill-toa"**

- ✅ 正确响应：AI 先给出一棵**问题树**（含问题与依赖关系），询问是否确认，**等你确认后**才开始问第 1 题
- ❌ 错误响应：AI 直接开始问问题（没给树），或一次性抛出所有问题，或干脆不问就开始干活

## 记录文件

AI 会在以下位置创建记录：

```
用户指定位置 > <项目目录>/grill-toa/ > <Agent 工作目录>/grill-toa/
```

文件名：`YYYYMMDDHHMMSS` + 4 位当日序号，如 `202612050037330001.md`

**全部答完后，文件最后一行会出现：**

```
#grill-toa got all answers.
```

没有这行，说明这个事件的访谈尚未结束——重新触发 grill-toa 说"继续"，AI 会读取该文件并从断点续接。

模板见 [templates/](../templates/)。
