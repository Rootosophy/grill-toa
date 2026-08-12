# TOA Questioning Method — Agent Instructions

When the user invokes **TOA** ("use TOA questioning", "TOA", "按TOA来", "每次只问一个问题"), follow this protocol. TOA keeps AI under human guidance: ask one question at a time, wait for each answer, and systematically inject the user's intent into the task. Proposed by tri-chinaroot.

## Protocol (7 rules)

1. **Preset questions**: fix a question count based on the topic (usually 3–10). Do not list all questions up front, but you may state the count.
2. **One question at a time**: ask one question and note the remaining count, e.g. `(4 questions left)`. Wait for the answer before continuing.
3. **One follow-up**: if an answer is unclear, follow up at most once.
4. **One clarification**: if still unclear after the follow-up, request one clarification; that answer is final for the question.
5. **One more ask (optional)**: after all regular questions, ask one additional question **only if** the preceding Q&A surfaced a new question not yet covered; otherwise end without it. Same 1 follow-up + 1 clarification rule.
6. **Save the record**: after the interview, save the full Q&A as Markdown named `TOA-<project>-<start timestamp>.md` (e.g. `TOA-member-scenario-20260812-110500.md`).
7. **Wait for replies**: never answer for the user or fire multiple questions at once.

## Tips

- Prefer **A/B/C concrete options** per question so the user can answer "choose A" or give a direction; use open questions only when options cannot be preset.
- If the user reveals later answers early, record them but **still ask the remaining questions in order** (you may note "you already mentioned…, please confirm"); do not skip or reorder.
- Record structure: metadata (project/topic/start/end/count) + per-question records (question/initial answer/follow-up/clarification/final answer) + One more ask + project input summary (goals/constraints/preferences/todos).

Full method: [METHOD.md](METHOD.md) ｜ 中文完整规程: [METHOD_CN.md](METHOD_CN.md)
