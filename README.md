# 🥩 grill-toa

> **Grill + TOA (To Actually) — ask until the AI can actually do the work.**
>
> Proposed by [Rootosophy](https://github.com/Rootosophy) ｜ 中文版: [README_CN.md](README_CN.md)

---

## The more detail you give, the more thoroughly the AI gets it wrong

"Build me an AI implementation analysis for our membership operations."

Three days later it delivers a 40-page report: 12 scenarios, 8 technical routes, a business architecture diagram, three metric frameworks.

You close it after two pages. All you needed was **one page for Monday's report to your boss**.

**The problem isn't that the AI is dumb. It's that you didn't say — and it didn't ask.**

It assumed you wanted "a complete analysis" while you wanted "one page." It never had a chance to learn the difference, because it never asked.

---

## What grill-toa does

### 1. Shows you the map first

Before asking anything, the AI lays out the entire **question tree**: how many questions, which ones depend on which, and what it will do depending on your answer to each.

**It starts only after you confirm.** Don't like it? Change it.

This is the practical payoff: **you know how long this will take before you open the door.** No discovering the direction was wrong at question 5.

### 2. Every question gets an answer

It only asks what's necessary — so everything it asks, it needs.

**Skipped questions don't disappear.** After the next answer it comes back: "Q3 is still unanswered, and it still decides X — answer now?" Unless your answers already made it moot, in which case it says so plainly: "Q3 is no longer needed after your answer to Q4."

### 3. Writes to disk as it goes

Every answer is written into a Markdown file immediately, with a timestamp.

Network drops, you fall asleep, the laptop closes — **the file is still there.** Come back and say "continue": it reads the file, not the chat history, and picks up where you stopped.

The interview is only over when the last line of that file reads:

```
#grill-toa got all answers.
```

**No such line, no finished interview.**

---

## A full conversation

```
You: grill-toa, ask me everything I need to settle for an AI
     implementation plan on membership operations

AI:  Here's the question tree — 6 questions:

     Q1  Which business line is being validated?   ← no deps
     Q2  Who reads the result?                     ← no deps
     Q3  What's the time window?                   ← depends on Q1
     Q4  Do you have baseline data?                ← depends on Q1
     Q5  Conclusion first, or data first?          ← depends on Q2
     Q6  What counts as failure?                   ← depends on Q3

     Confirm this structure? You can add, remove, or change.

You: Make Q6 "how long with no effect before we stop"

AI:  Adjusted — 6 questions total, Q6 is now "how long with no
     effect before we stop", depends on Q3. Confirm?

You: Yes

AI:  Q1 — Which business line is being validated?
     A Membership ops — I'll work around acquisition / retention / repeat purchase
     B Support efficiency — I'll work around response time and first-contact resolution
     C Data reporting — I'll work around query speed and metric consistency

You: A

AI:  Answered 1 · Skipped 0 · Remaining 5 · Total 6

     Q2 — Who reads the result?
     A Department head — I'll structure it for a briefing, conclusion first
     B Frontline staff — I'll structure it as actionable steps
     C Just for me — I'll keep the reasoning and data sources

You: Skip this one

AI:  ⏸ Q2 parked. Answered 1 · Skipped 1 · Remaining 5 · Total 6

     Q3 — What's the time window?
     ...

(eventually)

AI:  ✅ All answered.
     Record: grill-toa/202612050037330001.md
     Next I will: build a conclusion-first briefing on membership ops
     around acquisition / retention / repeat purchase, scoped to the
     4-week window you specified...
```

---

## How it differs

| | Just let the AI work | Interrogate relentlessly | **grill-toa** |
|---|---|---|---|
| Know the cost up front | No | No | **Yes (the tree is shown)** |
| Can it grow without end | — | Possibly, with no horizon | **No (questions stay inside the tree)** |
| What if the session breaks | — | Start over | **File survives, resume** |
| Did it actually understand | You find out at delivery | You get worn down first | **Checkable after every answer** |

---

## What a record looks like

Every answer keeps two fields:

```markdown
**Your words**: A
**My understanding**: You chose membership ops; I'll design the validation
around acquisition, retention and repeat purchase.
```

**Why two fields**: if the AI understood you backwards, you catch it on the spot — not after it has done three days of work in the wrong direction.

Months later, or with someone else taking over, these two fields still show how your instruction was read at the time.

---

## Install

```bash
git clone https://github.com/Rootosophy/grill-toa.git
```

| Tool | Install |
|---|---|
| **Claude Code** | `cp -r grill-toa ~/.claude/skills/grill-toa` |
| **Codex (OpenAI)** | Copy to `~/.codex/skills/grill-toa/`, or copy `AGENTS.md` to your project root |
| **Cursor** | Copy `install/cursorrules.example` to project root, rename to `.cursorrules` |
| **Codebuddy (Tencent)** | Copy `install/CODEBUDDY.md` to project root |
| **Workbuddy** | Copy `install/WORKBUDDY.md` to project root |
| **Any tool** | Install `SKILL.md`, or add to your system prompt: "When I say grill-toa, build a question tree for me to confirm, then ask one question at a time, every answer required, writing each answer to a Markdown file immediately" |

**Trigger it** by saying:

> **grill-toa**

Detailed install matrix: [install/INSTALL.md](install/INSTALL.md)

---

## What it doesn't do

- **Doesn't decide for you** — no "recommended: A". It tells you what each option will make the AI do; the choice stays yours.
- **Doesn't judge your idea** — if it thinks the plan is flawed, it won't argue. It just makes sure your meaning is captured.
- **Not for one-sentence tasks** — if the work is already unambiguous, just do it.

---

## Example record

[examples/record-example-en.md](examples/record-example-en.md) ｜ [中文](examples/record-example-zh.md)

---

## Repository layout

```
grill-toa/
├── SKILL.md                   # Core skill definition (Claude Code / Codex)
├── AGENTS.md                  # Generic agent instructions (Cursor / Copilot, etc.)
├── METHOD.md / METHOD_CN.md   # Full execution protocol (EN / CN)
├── README.md / README_CN.md   # This guide
├── templates/                 # Record templates (EN / CN)
├── examples/                  # Real execution records (anonymized)
├── install/                   # Per-tool install files
├── LICENSE                    # Custom license
└── CITATION.cff               # Citation format
```

---

## License

Free for **non-commercial** use; before public use, open a GitHub Issue in this repository to notify the author and credit `Rootosophy`; **commercial use requires a separate agreement**. See [LICENSE](LICENSE).
