# Grill-TOA: Key decisions before publishing a project

> Started: 2026-08-12 11:40:22 ｜ Answered 6 · Skipped 0 · Remaining 0 · Total 6
>
> **An example record (dialogue taken from a real session, reformatted to grill-toa 2.0).** It shows the new mechanics: the question tree is presented for confirmation before any question is asked, every question must be answered, each answer keeps "your words" and "my understanding" as separate fields, and the completion marker is written as the file's last line once everything is settled.

## Question tree

```
Q1  IP strategy?               ← no deps
Q2  Licensing model?           ← depends on Q1
Q3  Attribution?               ← depends on Q1
Q4  Publishing platform?       ← no deps
Q5  Target audience?           ← depends on Q4
Q6  Title and one-line pitch?  ← depends on Q5
```

**User confirmed**: "Go ahead."

## Answers

### Q1 IP strategy?

**Question**: Which IP strategy do you prefer for this method?
**Options**:
- A Fully open, no reservations — I'll write the README and terms under an MIT-style licence
- B Attribution plus commercial restriction — I'll state non-commercial free, commercial by arrangement
- C Keep it private — I'll only produce local docs, no publishing material

**Your words**: B — free for non-commercial use but attribution required, commercial needs a talk
**My understanding**: Attribution plus non-commercial-free model; the README must state that commercial use requires separate negotiation
**Time**: 2026-08-12 11:41:05

### Q2 Licensing model?

**Question**: Which licence wording?
**Options**:
- A Standard open-source licence (MIT/Apache) — I'll use the standard text
- B Custom licence — I'll draft simple non-commercial + attribution terms
- C Placeholder "all rights reserved" for now — I'll fill it in later

**Your words**: B
**My understanding**: Draft a custom licence covering non-commercial free use, mandatory Issue notification for public use, and separate agreement for commercial use
**Time**: 2026-08-12 11:42:18

### Q3 Attribution?

**Question**: How should the author be credited?
**Options**:
- A Real name — I'll credit it in README and LICENSE
- B GitHub handle — I'll use the handle as the credit
- C Anonymous — I'll write only "the author"

**Your words**: A — no, B, use the GitHub account
**My understanding**: Credit with the GitHub handle; no real name appears anywhere
**Time**: 2026-08-12 11:43:30

> One correction happened here: the user picked A, then switched to B. **B is final.**

### Q4 Publishing platform?

**Question**: Where does this launch first?
**Options**:
- A GitHub — I'll prepare README, LICENSE, CITATION and the standard files
- B Personal blog + PDF — I'll prepare a long-form article and a printable version
- C Both — I'll prepare two sets of material

**Your words**: A, GitHub first
**My understanding**: Launch as a GitHub repository with the standard open-source files
**Time**: 2026-08-12 11:44:12

### Q5 Target audience?

**Question**: Who is this written for?
**Options**:
- A Heavy AI users — I'll write on the assumption you already do real work with AI
- B AI tool developers — I'll emphasise implementation and integration
- C Enterprise managers — I'll emphasise outcomes and governance

**Your words**: A
**My understanding**: Written for practitioners who already use AI heavily; the README assumes hands-on experience
**Time**: 2026-08-12 11:45:40

### Q6 Title and one-line pitch?

**Question**: What title and one-line positioning?
**Options**:
- A Emphasise "listens to you" — I'll lead with "make the AI listen to you, not decide for you"
- B Emphasise "structure" — I'll lead with "a structured elicitation protocol"
- C Emphasise "efficiency" — I'll lead with "a conversation style with fewer reworks"

**Your words**: B is good, but I want Grill in the title
**My understanding**: Title becomes grill-toa; positioning leads with structured elicitation while keeping the Grill semantics
**Time**: 2026-08-12 11:46:55

## Final summary

What I will do next:
1. Draft the LICENSE under the custom terms (non-commercial free, Issue notification for public use, commercial by arrangement)
2. Credit the author by GitHub handle in README and CITATION
3. Create the GitHub repository with README (EN/CN), METHOD, SKILL, AGENTS and templates
4. Title: grill-toa; positioning: structured elicitation, keeping the Grill semantics

---

#grill-toa got all answers.
