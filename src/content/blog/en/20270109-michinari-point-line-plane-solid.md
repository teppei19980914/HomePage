---
title: "Does a Dot in a Vocab Notebook Ever Become a Line?"
description: "A word in a notebook is just a dot until it connects to work. Why I built Michinari's goal chat to push dots toward lines, planes, and solids — still a hope."
date: 2027-01-09
tags: ["Michinari", "Side Project", "Certifications", "AI-Driven Development", "Career"]
---

A word written in a study notebook is just a dot the moment you write it. It only becomes a line once it shows up in a real conversation at work and you think, "oh, that's when you use this." That's a feeling I've had more than once, and it's the reason I built a certification-exam goal type and a [goal consultation chat](/HomePage/en/product/michinari/) into my side project [Michinari](/HomePage/en/blog/20260831-michinari-story/) — to nudge that dot-to-line moment along.

## Notebooks and sticky notes weren't enough to make knowledge systematic

I used to keep a notebook of vocabulary while studying. I tried sticky notes too, but neither got me to systematic, structured knowledge. Every word I wrote down stayed an isolated dot — a definition captured at the moment I wrote it, nothing more.

## The moment a dot becomes a line

The turning point was hearing a word I'd written down show up, unprompted, in a real work conversation later. "Oh, that's what this is for" — that's the moment two dots get joined into a line. Combine that knowledge with other knowledge and pitch it to a client, and lines join into a plane. Pitch that plane from multiple angles to decision-makers further up, and planes join into a solid. Those four stages are the metaphor I built into Michinari.

```mermaid
flowchart LR
    A["Dot<br/>Memorize a term"] --> B["Line<br/>Understand it at work"]
    B --> C["Plane<br/>Combine it into a pitch"]
    C --> D["Solid<br/>Pitch it from multiple angles, upward"]
```

The reason I built an AI conversation into the certification goal type was to nudge the rote-memorization "dot" a little closer to a line, through dialogue with NewtonX — the internal AI agent platform I have access to.

## What actually helped, studying for a real exam

Whether or not that metaphor has paid off in practice is a separate question from whether Michinari itself has lowered my load — and on that front, I have a concrete answer. I run my day job, exam prep, and this side project in parallel, and the only time I can spend on exam prep is my commute and lunch break. Within that, the thing that helped most while studying for Japan's Registered Information Security Specialist exam was the [goal consultation chat](/HomePage/en/product/michinari/).

It's a feature that lets me ask an AI, based on everything I've logged, "roughly where do I stand right now?" and "what should I do next to pass?" Being able to check those things through conversation, instead of having to step back and judge them myself, cut real time off the decision-making itself. Even without much time to spare, I had a genuine sense of steadily closing the gap toward passing. As of writing this, results aren't out yet — I'll update this post once they are.

## What hasn't happened yet — and why I'm saying so plainly

I want to be honest about something. The concrete event of "knowledge logged in Michinari actually became a line, a plane, a solid" hasn't happened yet. The dot-becomes-a-line feeling itself is rooted in past work experience; whether Michinari as an app actually connects logged knowledge to real-world use is still a hypothesis. To be clear, this isn't a success story I'm reporting after the fact — it's **something I hope happens**, built into what I made.

The next exam where I'll put that to the test is [the PMP](/HomePage/en/blog/20270106-pmp-practice-exam-decision-order/). Michinari's flashcard feature includes "situational cards" — a heading, a scenario, a question, the best response, and an explanation — designed for exams that ask you to read a situation and pick the best response. That's exactly the shape of a PMP question, which lines up neatly with why I built it in the first place.

## Closing

What I want Michinari to support isn't passing an exam by itself, but the moment after that, when knowledge actually connects to real work. Memorizing dots is still slow, unglamorous work, and that hasn't changed. What I'm trying to build, through conversation with AI, is a better chance that those dots eventually turn into something usable — a line, a plane, a solid. As I wrote in [Why Study Certifications When AI Exists?](/HomePage/en/blog/20260617-back-to-basics-study/), my relationship with studying itself hasn't changed. What I want to change is the odds of what comes after.

## Related Articles

- [A Road That Rewrites Itself: Why I Built Michinari](/HomePage/en/blog/20260831-michinari-story/) — Michinari's overall design philosophy and where its name comes from
- [Falling Behind Doesn't Have to Break the Plan: Michinari's Certification Tracker](/HomePage/en/blog/20260903-michinari-adaptive-study-plan/) — how the certification plan rebalances daily workload instead of piling up backlog
- [Michinari Product Page](/HomePage/en/product/michinari/) — the full feature list, including the goal consultation chat
- [PMP Practice Exam: Only 1 Wrong Answer Was a Knowledge Gap](/HomePage/en/blog/20270106-pmp-practice-exam-decision-order/) — my study log for the PMP, the next exam I'm putting this to the test with
- [Why Study Certifications When AI Exists? Back to Basics](/HomePage/en/blog/20260617-back-to-basics-study/) — why I still study for exams in the first place
