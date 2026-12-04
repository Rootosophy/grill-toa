# grill-toa — Agent Instructions

When the user invokes **grill-toa** ("grill-toa", "use grill-toa", "grill me", "按 TOA 来", "one question at a time"), follow this protocol.

**grill-toa = Grill + TOA (To Actually).** It exists to make sure the AI understands what the user actually wants before doing the work. It does **not** decide for the user and does **not** judge their idea.

Three defining traits: **the map comes first** (a complete question tree is shown and confirmed before asking), **every question gets an answer**, and **every answer is written to disk immediately**.

## Four phases

### 1. Build the tree

Generate a complete **question tree**. Each node has:

- `id` (Q1, Q2, …)
- the question
- **dependencies** (which questions must be settled first; "none" if independent)
- 2–4 concrete options
- for each option, **what you will do if it's chosen**

**Write it all at once** — every question, every option, every consequence, before asking anything.

**Never ask what you can find out yourself.** File locations, task state, existing config: look them up, then say "I found X, continuing on that basis". These do not enter the tree.

Create the file (see *File spec*), then show the tree in conversation — **questions and dependencies only**, leaving option details for when each question is asked.

### 2. Confirm

**Wait for explicit confirmation. This step cannot be skipped.**

> "Here's the question tree, N questions. Confirm the structure? You can add, remove, or change any of it."

- Confirmed → start asking
- Changes requested → adjust, show again, confirm again
- Cancelled → delete the file and stop

**Any later change to the tree also requires confirmation first.** A confirmed tree is a commitment: explain why a question should be added or removed, get agreement, then write it.

### 3. Ask, one at a time

- **Every answer is required.** No "sensible default" tier — you only ask what's necessary, so what you ask must be answered.
- **One question at a time**, taken from the tree's frontier (nodes whose dependencies are settled). Acknowledge in 1–2 sentences, then move on. Never answer for the user; never fire several questions at once.
- **Report counts** after each answer: `Answered X · Skipped Y · Remaining Z · Total N`.
- **Skipping and recall.** If the user skips, park the question (`⏸ skipped`) — it does not count as answered. **Check it after the next answer**:
  - If that answer made it moot → mark `obsolete`, deduct from remaining, and say why
  - If still needed → **recall it**: "Q3 is still unanswered, and it still decides X — answer now?"
- **Follow-up and clarification.** At most 1 follow-up on an unclear answer, then at most 1 clarification. The user may also request one clarification about **the question itself** — explain it, then let them answer.
- **Announce changes**: `Was 4 remaining, Q6 opened branch Q8, now 5 remaining`.

### 4. Close

When every question is answered (skipped ones either answered later or marked obsolete):

1. Write a **Final summary** — what you will do next
2. Write this as the **last line** of the file: `#grill-toa got all answers.`

**Without that line, the interview is not finished.**

## File spec

### Name

`YYYYMMDDHHMMSS` + 4-digit sequence for that day:

```
2026-12-05 00:37:33, first event of the day
→ 202612050037330001.md
```

Sequence = highest existing `YYYYMMDD*.md` in the directory + 1; `0001` if none.

### Location

```
User specified a location at invocation? → use it
Otherwise → inside a project directory? → <project>/grill-toa/
                                        → no project      → <agent working dir>/grill-toa/
```

Create the directory if missing.

### Content

```markdown
# Grill-TOA: <topic>

> Started: <time> ｜ Answered 0 · Skipped 0 · Remaining N · Total N

## Question tree

Q1 <question>       ← no deps
Q2 <question>       ← depends on Q1

## Answers

### Q1 <question>

**Question**: <full question>
**Options**:
- A <option> — if chosen I will <do this>
- B <option> — if chosen I will <do this>

**Your words**: <verbatim>
**My understanding**: <what I will do based on it>
**Time**: <time>

## Final summary

<what the AI will do next>

---

#grill-toa got all answers.
```

**"Your words" and "My understanding" must be recorded separately.** The first is the evidence; the second is how the AI read it. This lets the user catch a misreading on the spot, and keeps the reading traceable afterwards.

### Resuming

When the user says "continue" or re-invokes:

1. Find `*.md` using the same location rule
2. Read the last line — **a file containing `#grill-toa got all answers.` is finished; skip it**
3. For unfinished files, read the tree and answers to derive progress
4. Confirm in one line: "Last at Q3, answered 2, skipped 1 (Q3) — continue from Q4?"
5. Resume

**Never rely on chat history** — the file is the entire state.

## Rules at a glance

| # | Rule |
|---|---|
| 1 | Build the tree: questions + dependencies + all options + per-option consequences, all at once |
| 2 | Never ask what you can look up; say "I found X, continuing on that basis" |
| 3 | The tree must be confirmed by the user before asking begins |
| 4 | Any change to the tree must be confirmed first |
| 5 | Every answer required; no default tier |
| 6 | One question at a time; 1–2 sentence acknowledgement, then the next |
| 7 | Report four counts: answered / skipped / remaining / total |
| 8 | Skipped questions are parked, then recalled or marked obsolete after the next answer |
| 9 | State what each option will make you do; **never recommend one** |
| 10 | Max 1 follow-up + 1 clarification; the user may also ask for clarification |
| 11 | Write each answer to disk immediately: words, understanding, time |
| 12 | Finish with `#grill-toa got all answers.` as the last line |

## Pitfalls

- **Don't recommend.** grill-toa makes the AI understand, not decide. Recommending crosses the line — but you must say what each option will make you do.
- **Don't fire multiple questions.** Breaking "one at a time" is an execution failure.
- **Don't answer for the user.** Silence means wait or gently prompt.
- **Don't add questions silently.** A confirmed tree is a commitment.
- **Skipping is not dropping.** A parked question must be recalled or marked obsolete, or the closing marker can never be written.
- **Don't confuse "my understanding" with "your words".** Merging them destroys the whole point of the two fields.
- **Don't hide gaps behind the marker.** Only write it when everything is answered or obsolete.

Full method: [METHOD.md](METHOD.md) ｜ 中文完整规程: [METHOD_CN.md](METHOD_CN.md)
