# TOA Questioning Method: Full Protocol

> Version: 1.0.0 (2026-08-12) ｜ Author: tri-chinaroot

## 1. Purpose

TOA is a user-created, explicitly named questioning method to keep AI working under human guidance: the AI asks the user questions one at a time around a topic, waiting for each answer before continuing, thereby systematically injecting the user's intent into the task. If the user says "use TOA questioning" or "TOA" at the start of a session, execute this protocol immediately.

## 2. Triggers

- The user explicitly says "use TOA questioning", "TOA questions", or "follow TOA";
- The user describes a flow of "preset a question count, then ask one question at a time".

## 3. Execution Rules

1. **Preset questions**: fix a number of questions based on the topic (usually 3–10, depending on complexity). Do not list all questions up front, but you may state the count.
2. **One question at a time**: ask one question and note the remaining count, e.g. `(4 questions left)`. Wait for the answer before asking the next.
3. **One follow-up**: if you have doubts or objections to an answer, follow up at most once.
4. **One clarification**: if still unclear after the follow-up, request one clarification; that clarification answer is final for the question.
5. **One more ask (optional)**: after all regular questions, one additional question may be asked **only if** the preceding Q&A surfaced a new question not yet covered, with the same 1 follow-up + 1 clarification rule; **otherwise, end without it**.
6. **Save the record**: after the interview, save the full Q&A record as Markdown named `TOA-<project>-<start timestamp>.md`. Default time format `YYYYMMDD-HHmmss`, e.g. `TOA-member-scenario-20260812-110500.md`; follow the user's specified format if any.
7. **Wait for replies**: after asking a question, wait for the user's answer; never answer for the user or fire multiple questions at once. Pause when the user is offline and continue after they reply.

## 4. Record Structure

Use `templates/record-template-en.md` as the template, containing:

- **Metadata**: project name, topic, start time, end time, question count;
- **Per-question records**: original question, initial answer, follow-up, clarification, final answer;
- **One-more-ask record** (omit when there is no new question);
- **Project input summary**: structured inputs distilled from the final answers (goals, constraints, key preferences, todos/next actions, other).

## 5. Usage Tips

- **Prefer A/B/C options**: decision-oriented and fast-converging. Attach 2–4 concrete options to each question (e.g. "A publish ASAP / B publish after internal use / C wait for product"), so the user can reply "choose A" or give a direction — more efficient than open questions; use open questions only when options cannot be preset.
- **When the user reveals later answers early, still ask in order**: users often reveal answers to questions 2 and 3 in the answer to question 1 (e.g. "no patents" plus licensing preference). Record the information, but still ask the remaining questions in the preset order (you may note "you already mentioned…, please confirm"); do not skip or reorder.
- **After each execution**: write the key conclusions back to the session record; the record file itself is the archive — do not write to long-term memory.

## 6. Pitfalls (Common Failure Modes)

| Failure mode | Description |
|---|---|
| Asking multiple questions at once | TOA's core is "one question at a time, wait for the answer"; violating it is execution failure |
| Answering for the user | When the user is silent, only wait or gently remind; never guess and continue |
| Exceeding follow-up/clarification limits | At most 1 follow-up + 1 clarification per question; after that, take the clarification answer as final and move on |
| Asking One more ask for its own sake | One more ask is conditional: ask only if the preceding Q&A surfaced a new question; otherwise end directly — do not add it just to reach a quota |
| Nonstandard filenames | The filename must contain the project name and start time: `TOA-<project>-<YYYYMMDD-HHmmss>.md` |
