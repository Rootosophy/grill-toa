# 🎯 TOA Questioning Method — Make AI Listen to You, Not Decide for You

> **One conversation. Seven rules. Turn any AI tool from "doing the work for you" into "taking orders from you."**
> Proposed by [tri-chinaroot](https://github.com/tri-chinaroot) ｜ 中文版: [README_CN.md](README_CN.md)

---

## 😤 Ever had this experience?

You ask AI to "analyze our membership operations" — and it instantly produces a long, professional-looking answer that **isn't what you wanted at all**. Because it never knew your real intent, it made every decision for you.

**TOA flips the script**: instead of answering first, the AI **interrogates you, one question at a time** — each question waits for your answer, injecting your judgment into every key decision point. **AI writing for you vs. AI writing under your command — that's the difference.**

---

## ⚡ How It Works in 30 Seconds

```
You:   Use TOA questioning, help me pick AI use cases
AI:    Sure, 5 questions total (5 left)
       Q1: Which scenario to validate first?
       A Membership ops  B Support efficiency  C Data reports  D Other
You:   A
AI:    (4 left) Q2: Validation window?
       A 2 weeks  B 4 weeks  C 8 weeks
You:   4 weeks
       ...(waiting for each answer; max 1 follow-up + 1 clarification per question)
AI:    Regular questions done. Add one more ask?
You:   Sure
AI:    ✅ Record saved: TOA-member-scenario-20260812-110500.md
```

**Your intent leads throughout**: the AI asks the right questions, you make the calls — **decision power stays with you.**

---

## 📜 The 7 Core Rules

| # | Rule | Note |
|---|---|---|
| 1 | **Preset questions** | Fix a count based on the topic (3–10); state the count but don't list all |
| 2 | **One at a time** | Ask 1 question + note remaining count; wait for the answer |
| 3 | **Max 1 follow-up** | Per unclear answer |
| 4 | **Max 1 clarification** | After the follow-up; that answer is final |
| 5 | **One more ask** (optional) | Only if the preceding Q&A surfaced a new question; otherwise skip |
| 6 | **Save the record** | Generate `TOA-<project>-<timestamp>.md` full Q&A record |
| 7 | **Wait for replies** | Never answer for the user; never fire multiple questions |

**Full protocol**: [METHOD.md](METHOD.md) (with tips & failure modes) ｜ [METHOD_CN.md](METHOD_CN.md)

---

## 🚀 Get Started in 3 Steps

```bash
# Step 1: Download
git clone https://github.com/tri-chinaroot/toa-questioning.git
# Or download ZIP: repo page → Code → Download ZIP
```

**Step 2: Install into your AI tool** (pick one)

| Tool | Install |
|---|---|
| **Claude Code** | `cp -r toa-questioning ~/.claude/skills/toa-questioning` |
| **Codex (OpenAI)** | Copy the repo to `~/.codex/skills/toa-questioning/`, or copy `AGENTS.md` to your project root |
| **Cursor** | Copy `install/cursorrules.example` to project root, rename to `.cursorrules` |
| **Codebuddy (Tencent)** | Copy `install/CODEBUDDY.md` to project root |
| **Workbuddy** | Copy `install/WORKBUDDY.md` to project root |
| **Any tool (universal)** | Paste one line into custom instructions: "When I say 'use TOA questioning', ask one question at a time, wait for each answer, max 1 follow-up + 1 clarification per question, then save a record" |

**Step 3: Trigger it** — say to your AI:

> **"Use TOA questioning"**

The AI should reply "N questions total" and ask only Q1, then wait. 🎉 Done!

> 📖 Detailed install matrix & verification: [install/INSTALL.md](install/INSTALL.md)

---

## 🧩 Why TOA Works

- **Systematic intent injection**: a preset question count covers key dimensions — no omissions, no skipping;
- **Decision-oriented**: A/B/C concrete options per question — fast convergence, no open-ended rambling;
- **Clear human-AI boundary**: the AI never decides for you; final judgment stays yours;
- **Traceable**: full Q&A records are archived automatically — project inputs at a glance.

---

## 🗂 Repository Layout

```
toa-questioning/
├── README.md / README_CN.md   # This guide (with install instructions)
├── METHOD.md / METHOD_CN.md   # Full execution protocol (EN/CN)
├── SKILL.md                   # Standard Agent Skill (Claude Code / Codex, etc.)
├── AGENTS.md                  # Generic agent instructions (Codex / Cursor / Copilot, etc.)
├── templates/                 # Record templates (EN/CN)
├── install/                   # Per-tool install files (Cursor/Codebuddy/Workbuddy/guide)
├── LICENSE                    # Custom license
└── CITATION.cff               # Citation format
```

---

## 📄 License

Free for **non-commercial** use; before public use, open a GitHub Issue in this repository to notify the author and credit `tri-chinaroot`; **commercial use requires a separate agreement**. See [LICENSE](LICENSE).
