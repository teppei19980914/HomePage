---
title: "PMP Practice Exam: Only 1 Wrong Answer Was a Knowledge Gap"
description: "I scored 58% on 240 PMP practice questions. Of the 88 wrong answers I could analyze, only 1 came from not knowing a term — the rest were about decision order."
date: 2027-01-06
tags: ["PMP", "Certifications", "Project Management", "Study Methods", "Career"]
---

After [my PMP application got approved](/HomePage/en/blog/20270103-pmp-application-process-record/), I worked through 240 practice questions. I scored 58%.

Of the 88 wrong answers I had notes on, **only 1 came down to not knowing a term**. Most of the rest came from being out of step with how PMI (the organization behind the PMP) thinks about one of three things: what to do first, who decides, and what to measure. Closing knowledge gaps wasn't the fix — fixing my decision order was.

> Every example question here is my own invention. PMI Study Hall's actual questions, answer choices, and explanations are copyrighted, so none of that appears below. The eight categories aren't an official PMI taxonomy either — they're patterns I pulled from my own wrong-answer notes, with an AI assisting the classification and counting.

## Round one: 139 of 240, a 58% score

```mermaid
%%{init: {"theme":"base","themeVariables":{"pie1":"#2F7FB8","pie2":"#F2B26B"}}}%%
pie showData
    title Round One Results (240 Questions)
    "Correct" : 139
    "Incorrect" : 101
```

| Item | Detail |
|---|---|
| Questions | 240 (80 each: People, Process, Business Environment) |
| Correct / Incorrect | 139 / 101 (58%) |
| Wrong answers analyzed | 88 (13 more had no notes) |
| Gap to a 70% target | 29 questions (need 168 correct) |

I'm a systems engineer and team lead, scheduled to sit the exam on March 21, 2027.

## Sorting 88 wrong answers into 8 patterns

I lined up what I thought at the time against PMI's reasoning, question by question, and sorted the gap into eight patterns.

```mermaid
%%{init: {"themeVariables":{"xyChart":{"plotColorPalette":"#2F7FB8"}}}}%%
xychart-beta horizontal
    title "Wrong Answers by Pattern (88 Total)"
    x-axis ["1", "2", "3", "4", "5", "6", "7", "8"]
    y-axis "Questions" 0 --> 18
    bar [16, 10, 12, 11, 8, 8, 11, 12]
```

Patterns 1–8 are detailed in the table below.

| # | What I did in round one | What PMI expects | Count |
|:-:|---|---|:-:|
| 1 | Act fast, escalate fast | Understand cause and impact before acting | **16** |
| 2 | Fix it with a rule or tool | Address the person's reason first | 10 |
| 3 | Decide alone, or hand it off entirely | Bring decision-makers together to decide | **12** |
| 4 | Measure by budget, schedule, satisfaction | Measure by commitments and value | 11 |
| 5 | Treat regulations as negotiable | Lock down fixed constraints first | 8 |
| 6 | Reject or accept a change on the spot | Route changes through formal change control | 8 |
| 7 | Resolve it and move on | Get ahead of it and build it into the process | 11 |
| 8 | Revisit a closed phase, or jump ahead | Answer only for the current phase | **12** |

Pattern 1 was the biggest, and patterns 1–3 alone account for 38 questions. Since I'm only 29 questions short of 70%, those three are where fixing pays off fastest.

## The trap: "fix it with a system" doesn't always apply

I value building systems over relying on willpower, but that instinct produced some of my wrong answers. The dividing line is **whether the root cause is a person or a process**.

Say a senior colleague keeps sitting on code review requests. A "review within 24 hours" rule does nothing if they don't see the value in reviewing, and does nothing if they're underwater on an incident. It only helps when no deadline exists yet. In round one, I kept reaching for a rule or a tool before checking which of those was actually true — the instinct to build a system wasn't wrong, I was just **applying it too early**.

Memorizing "investigate first" as a blanket rule doesn't work either — if the cause is already known, re-investigating becomes pattern 8, misreading the phase. What actually matters is **whether the question has already told you the cause and impact**.

I also kept defaulting to "work out the best answer myself" when stakeholders disagreed. PMI's model favors pulling decision-makers together and deciding with them, because a PM rarely has the authority to decide alone — the sponsor funds it, the team builds it, and users are the ones who find it valuable. PMI itself describes a successful project as one that [delivers value worth the effort and cost it took](https://www.pmi.org/blog/project-success). Even the right call unravels later if the people with that authority were never brought in.

## The decision order I'm using for round two

Combining the three insights above, here's the one-page flow I now run through before reading the answer choices.

```mermaid
flowchart TD
    Q1["1. Regulation, safety, or ethics involved?"] -->|No| Q2["2. Cause or impact still unknown?"]
    Q1 -->|Yes| A1(["Fix the constraint, then adjust scope or sequence"])
    Q2 -->|No| Q3["3. Stakeholders disagree, or beyond my authority?"]
    Q2 -->|Yes| A2(["Ask the person / analyze with the team"])
    Q3 -->|No| Q4["4. Does this change the approved plan?"]
    Q3 -->|Yes| A3(["Bring decision-makers together to decide"])
    Q4 -->|No| A5(["Move to the next phase, build it into the process"])
    Q4 -->|Yes| A4(["Route it through change control with the impact noted"])
```

This is a personal heuristic built from my own mistakes, not an official PMI procedure. Even when step 1 applies, if the right response isn't settled yet, I keep going through steps 2 and beyond.

## Measuring round two by "could I explain why"

Round two uses the same questions, so getting the answer right can just mean I remember it. To catch that, I'm tracking whether I can explain *why the other choices are wrong*, separately from raw accuracy.

| Grade | State | Next step |
|:-:|---|---|
| A | Correct, and could explain why the other options were wrong | Done |
| B | Correct, but from memory or a guess | Retry in 1 week |
| C | Incorrect | Reread the reasoning, retry in 3 days |

The 70% target is my own goal, not PMI's — they don't publish a required passing score, so this isn't "70% guarantees a pass." It's just how I'm tracking my own progress.

## Takeaways

- Round one: 139 of 240 correct, a 58% score
- Of 88 analyzable wrong answers, only 1 was a knowledge gap
- The real gaps were about what to do first, who decides, and what to measure
- Round two uses the decision-order flow above, graded by whether I can explain *why*

If your certification score plateaus, try lining up your own reasoning against the correct reasoning for each wrong answer before adding more flashcards. In my case, the gap wasn't knowledge — it was a habit of thought. I'll report round two's numbers once they're in.

*PMP and PMI are trademarks or registered trademarks of Project Management Institute, Inc. This post is a personal study record and isn't affiliated with PMI.*

## Related Posts

- [Does a Dot in a Vocab Notebook Ever Become a Line?](/HomePage/en/blog/20270109-michinari-point-line-plane-solid/) — why I picked the PMP as the next exam to put this to the test on
- [PMP Application: 36 Months, Audit Prep, and One Mistake](/HomePage/en/blog/20270103-pmp-application-process-record/) — the application process that came before this round of practice exams
- [Falling Behind Doesn't Break the Plan — Why Michinari's Exam Schedule Never Piles Up](/HomePage/en/blog/20260903-michinari-adaptive-study-plan/) — the same planning approach I'm reusing for round two
- ["Black Box Thinking": Life's Too Short to Fail at Everything](/HomePage/en/blog/20260419-failure-science/) — where this habit of logging and analyzing failure started
