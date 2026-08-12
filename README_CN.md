# 🎯 TOA 询问法 —— 让AI听你的，而不是替你决定

> **一次对话，7条规则，让任何AI工具从"替你干活"变成"听你指挥"。**
> 由 [tri-chinaroot](https://github.com/tri-chinaroot) 提出 ｜ English: [README.md](README.md)

---

## 😤 你是否有过这种经历？

你让AI"帮我分析一下会员运营"，它立刻吐出一大篇——看起来专业，但**根本不是你要的东西**。因为：它不知道你的真实意图，就替你做了所有决定。

**TOA 反着来**：AI不再抢答，而是**一题一题地审问你**——每问一题，等你回答，把你的判断注入每一个关键决策点。**AI替你写，还是AI听你写，区别就在这里。**

---

## ⚡ 30秒看懂它怎么工作

```
你:   用TOA询问法，帮我确定AI落地场景
AI:   好的，共5题（还剩5题）
      第1题：优先验证的场景？
      A 会员运营  B 客服提效  C 数据报表  D 其他
你:   选A
AI:   （还剩4题）第2题：验证周期？
      A 2周  B 4周  C 8周
你:   4周
      ...（收到回答后再继续，每题最多1次追问+1次澄清）
AI:   常规问题结束，是否追加1个额外问题？
你:   好，问吧
AI:   ✅ 记录已保存: TOA-会员场景验证-20260812-110500.md
```

**全程你的意志主导**：AI负责问对问题，你负责给出判断——决策权永远在你手里。

---

## 📜 7条核心规则

| # | 规则 | 说明 |
|---|---|---|
| 1 | **预设问题** | 根据主题定数量（3–10题），告知题量但不提前列全部 |
| 2 | **逐题提问** | 每次只问1题 + 提示剩余题数，收到回答再继续 |
| 3 | **最多1次追问** | 对回答有疑问可追问1次 |
| 4 | **最多1次澄清** | 追问后仍不清可澄清1次，澄清答复即最终答复 |
| 5 | **One more ask**（可选） | 前面问答中发现新问题才追加1个额外问题；没有则不问 |
| 6 | **保存记录** | 生成 `TOA-项目名-时间.md` 完整问答记录 |
| 7 | **等待回复** | AI不替你回答，不连续抛题 |

**完整规程**：[METHOD_CN.md](METHOD_CN.md)（含使用建议与常见失败模式）｜ [METHOD.md](METHOD.md)（EN）

---

## 🚀 3步开始使用

```bash
# 第1步：下载
git clone https://github.com/tri-chinaroot/toa-questioning.git
# 或直接下载zip：仓库主页 → Code → Download ZIP
```

**第2步：安装到你的AI工具**（选一种即可）

| 工具 | 安装方式 |
|---|---|
| **Claude Code** | `cp -r toa-questioning ~/.claude/skills/toa-questioning` |
| **Codex (OpenAI)** | 复制仓库到 `~/.codex/skills/toa-questioning/`，或复制 `AGENTS.md` 到项目根目录 |
| **Cursor** | 复制 `install/cursorrules.example` 到项目根目录，改名 `.cursorrules` |
| **Codebuddy (腾讯)** | 复制 `install/CODEBUDDY.md` 到项目根目录 |
| **Workbuddy** | 复制 `install/WORKBUDDY.md` 到项目根目录 |
| **任何工具（万能方式）** | 在自定义指令/系统提示里粘贴一句话："当我说'用TOA询问法'时，每次只问一个问题，收到回答后再继续，每题最多1次追问+1次澄清，结束保存记录" |

**第3步：触发它** —— 对AI说：

> **"用TOA询问法"**

AI 应回答"共N题"，然后只问第1题并等你回答。🎉 完成！

> 📖 详细安装对照与验证方法：[install/INSTALL.md](install/INSTALL.md)

---

## 🧩 为什么TOA有效

- **意图系统性注入**：预设题量覆盖关键维度，不遗漏、不跳题；
- **决策导向**：每题给 A/B/C 具体选项，快速收敛，不开放闲聊；
- **人机边界清晰**：AI 不替你做决定，你保留最终判断权；
- **可追溯**：完整问答记录自动存档，项目输入一目了然。

---

## 🗂 仓库结构

```
toa-questioning/
├── README.md / README_CN.md   # 本说明（含安装方法）
├── METHOD.md / METHOD_CN.md   # 完整执行规程（EN/CN）
├── SKILL.md                   # 标准Agent Skill（Claude Code/Codex等直接使用）
├── AGENTS.md                  # 通用Agent指令（Codex/Cursor/Copilot等）
├── templates/                 # 记录模板（EN/CN）
├── install/                   # 各工具安装文件（Cursor/Codebuddy/Workbuddy/指南）
├── LICENSE                    # 自定义授权
└── CITATION.cff               # 引用格式
```

---

## 📄 授权

非商业使用**免费**；公开使用前请在GitHub Issues开一个Issue告知作者并署名 `tri-chinaroot`；**商业使用需另行协商**。详见 [LICENSE](LICENSE)。
