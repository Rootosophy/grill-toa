# TOA Questioning Method (Question-by-Question Elicitation Protocol)

TOA is a **human-guided AI elicitation protocol**: the AI asks the user questions one at a time around a topic, waiting for each answer before continuing, thereby systematically injecting the user's intent into the task. Proposed by tri-chinaroot.

## Why TOA

- Keeps AI working **under human guidance**, not making decisions for humans;
- Decision-oriented and fast-converging: each question offers A/B/C concrete options for the user to pick;
- Systematic intent elicitation: a preset question count covers key dimensions without omission.

## Core Rules (7)

1. **Preset questions**: fix a number of questions based on the topic (usually 3–10). Do not list all questions up front, but you may state the count.
2. **One question at a time**: ask a single question and note the remaining count, e.g. `(4 questions left)`. Wait for the answer before continuing.
3. **One follow-up**: if an answer is unclear, you may follow up at most once.
4. **One clarification**: if still unclear after the follow-up, request one clarification; that clarification answer is final for the question.
5. **One more ask**: after all regular questions, one additional question is allowed, with the same 1 follow-up + 1 clarification rule.
6. **Save the record**: after the interview, save the full Q&A record as Markdown named `TOA-<project>-<start timestamp>.md` (e.g. `TOA-member-scenario-20260812-110500.md`).
7. **Wait for replies**: after asking a question, you must wait for the user's answer; never answer for the user or fire multiple questions at once.

## How to Use

- Say "use TOA questioning" (or "TOA") to trigger the protocol;
- Full method: [METHOD.md](METHOD.md);
- Record template: [templates/record-template-en.md](templates/record-template-en.md);
- 中文版: [README_CN.md](README_CN.md) / [METHOD_CN.md](METHOD_CN.md)

## License

Free for non-commercial use; public use requires notifying the author via a GitHub Issue and attribution; commercial use requires separate agreement. See [LICENSE](LICENSE).
