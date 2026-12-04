# grill-toa: Full Execution Protocol

> Version: 2.0.0 (2026-12-05) ｜ Author: Rootosophy
>
> **grill-toa = Grill + TOA (To Actually)**

## 1. Positioning

grill-toa is a **question-by-question elicitation** protocol that makes sure the AI truly understands what the user wants before doing the work.

It does one thing: **asks until what the user actually wants is clear, and writes it down.**

It does **not** decide for the user, and does **not** judge the user's idea.

Three invariants:

1. **The map comes first** — a complete question tree is generated and confirmed before any question is asked
2. **Every question gets an answer** — only necessary questions are asked, so all of them must be answered
3. **Writes to disk as it goes** — the session can be interrupted at any point

## 2. Trigger

The user says "grill-toa", "use grill-toa", "grill me", "按 TOA 来", or asks for "one question at a time".

## 3. The four phases

### 3.1 Phase 1: Build the tree

Generate a complete question tree. Each node contains:

| Field | Meaning |
|---|---|
| `id` | Q1, Q2, … |
| question | the full question |
| dependencies | which questions must be settled first; "none" if independent |
| options | 2–4 concrete options |
| per-option consequence | **what the AI will do if that option is chosen** |

**Generate everything at once** — all questions, all options, all consequences, before asking anything.

**Never ask what you can find out yourself**: file locations, task state, existing configuration. Look them up and state "I found X, continuing on that basis". These do not enter the tree.

Write the file immediately (see §5), then show the tree in conversation — **questions and dependencies only**, leaving option detail for when each question is asked.

### 3.2 Phase 2: Confirm

**Wait for explicit confirmation. This step cannot be skipped.**

- Confirmed → start asking
- Changes requested → adjust, show again, confirm again
- Cancelled → delete the file and stop

**Any later change to the tree also requires confirmation first.** A confirmed tree is a commitment: explain why a question should be added or removed, get agreement, then write it.

### 3.3 Phase 3: Ask, one at a time

**1. Every answer required.** No "sensible default" tier — only necessary questions are asked, so all of them must be answered.

**2. One question at a time.** Take questions from the tree's frontier (dependencies settled). Acknowledge in 1–2 sentences, then move on. Never answer for the user; never fire several questions at once.

**3. Report four counts.** After each answer: `Answered X · Skipped Y · Remaining Z · Total N`.

**4. Skipping and recall.** When the user skips, mark the question `⏸ skipped` — it does not count as answered. **Check it after the next answer**:

- If that answer made it moot → mark `obsolete`, deduct from remaining, state the reason
- If still needed → **recall it**: "Q3 is still unanswered, and it still decides X — answer now?"

**5. Follow-up and clarification.** At most one follow-up on an unclear answer, then at most one clarification. The user may also request one clarification about **the question itself** — explain it, then let them answer.

**6. Announce changes.** Any addition or obsolescence states the reason: `Was 4 remaining, Q6 opened branch Q8, now 5 remaining`.

### 3.4 Phase 4: Close

When every question is answered (skipped ones either answered later or marked obsolete):

1. Write a **Final summary** — what the AI will do next
2. Write as the **last line** of the file: `#grill-toa got all answers.`

**Without that line, the interview is not finished.**

## 4. File specification

### 4.1 Name

`YYYYMMDDHHMMSS` + 4-digit daily sequence:

```
2026-12-05 00:37:33, first event of the day
→ 202612050037330001.md
```

Sequence = highest existing `YYYYMMDD*.md` in the directory + 1; `0001` if none.

### 4.2 Location

```
User specified a location at invocation? → use it
Otherwise → inside a project directory? → <project>/grill-toa/
                                        → no project      → <agent working dir>/grill-toa/
```

Create the directory if missing.

### 4.3 Content

Use `templates/record-template-en.md`. It contains:

- **Header**: topic, start time, four progress counts
- **Question tree**: all questions and dependencies
- **Answers**: per question — the full question, options, **the user's verbatim words**, **the AI's understanding**, and a timestamp
- **Final summary**: what the AI will do next
- **Last line**: `#grill-toa got all answers.`

**"Your words" and "My understanding" must be recorded separately.** The first is the evidence; the second is how the AI read it. This lets the user catch a misreading on the spot and keeps the reading traceable.

### 4.4 Resuming

When the user says "continue" or re-invokes:

1. Locate `*.md` using the same location rule
2. Read the last line — a file containing `#grill-toa got all answers.` is finished; skip it
3. For unfinished files, read the tree and answers to derive progress
4. Confirm in one line: "Last at Q3, answered 2, skipped 1 (Q3) — continue from Q4?"
5. Resume

**Never rely on chat history** — the file is the entire state.

## 5. Guidance

- **Prefer concrete options**: 2–4 per question, each stating what the AI will do if chosen. The user can answer "A".
- **Never recommend**: grill-toa does not decide for the user. Recommending crosses the line, but the consequences of every option must be stated.
- **If the user reveals later answers early**: record it, but still ask the remaining questions in tree order (you may note "you already mentioned…, please confirm"). Do not skip or reorder.
- **After each run**: the record file is the archive; nothing is written to long-term memory.

## 6. Pitfalls

| Failure mode | What it means |
|---|---|
| Recommending an option | Violates "does not decide for the user". State consequences and let them choose |
| Asking several questions at once | Breaking "one at a time" is an execution failure |
| Answering for the user | Silence means wait or gently prompt; never guess and continue |
| Adding questions silently | A confirmed tree is a commitment; additions must be approved first |
| Forgetting a skipped question | It must be recalled or marked obsolete, or the closing marker can never honestly be written |
| Asking what you could look up | Treating the user as a lookup service wastes the interview |
| Merging words and understanding | Combining the two fields destroys the point of recording them |
| Hiding gaps behind the marker | Write it only when everything is answered or obsolete |
| Exceeding follow-up limits | Max 1 follow-up + 1 clarification; the clarified answer is final |
