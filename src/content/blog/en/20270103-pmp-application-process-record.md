---
title: "PMP Application: 36 Months, Audit Prep, and One Mistake"
description: "A record of my PMP application as a team lead: counting 36 non-overlapping months, lining up audit references, and a mistake that cost ten days."
date: 2027-01-03
tags: ["PMP", "Certifications", "Project Management", "Career", "Audit Prep"]
---

My PMP (Project Management Professional) application got approved — something I mentioned briefly in [my 2026 year-in-review](/HomePage/en/blog/20261231-2026-year-in-review/). The application itself turned out to be harder than I expected, well before any exam studying started, so here's a record of what I actually did.

Starting point: a four-year bachelor's degree, four projects led as PM, PL, or team lead, and the 35-hour training requirement already completed on Udemy. Fees and screens here reflect what I saw in December 2026 — check the site of PMI (Project Management Institute, the nonprofit that runs the PMP exam) for anything current before you apply.

## The overall flow

After creating a PMI account, it came down to seven steps.

```mermaid
flowchart TD
    A[Enter education] --> B[Enter experience<br/>★the hard part]
    B --> C[Enter 35-hour training]
    C --> D[Confirm profile and submit]
    D --> E[Line up audit references]
    E --> F{Approved}
    F --> G[Pay the exam fee]
    G --> H[Schedule the exam]
```

From my first submission (Dec 13) to resubmission (Dec 23), approval, payment, and scheduling (Dec 29), the actual work took about two weeks. The gap exists because I wasted about ten days on my own mistake — more on that below.

## Counting experience was the hardest part

The application states it plainly: experience has to be led, not just participated in, and overlapping periods don't stack. With a bachelor's degree, you need **36 non-overlapping months of leadership experience** completed within the last 10 years. If two projects overlap, that overlap counts once, not twice.

I went through my work history and kept only four projects where I was PM, PL, or team lead, with no overlapping dates: an RPA (Robotic Process Automation — software that takes over repetitive manual work) rollout for sales admin work, a unit-test automation rollout, a second RPA rollout for invoicing, and a phased handover of settlement work — 38 months total. I dropped a project where my role was just engineer, and excluded the stretch of another project before I was promoted from developer to PL, since only the months after that promotion counted as "leading." I aimed a few months above the 36-month minimum on purpose, so one rejected project in an audit wouldn't drop me below it.

Each project summary needed objective, role, contributions, and outcomes, written as 100+ words of plain fact. I ran these through AI for editing, but didn't take every suggestion. A note that a promotion or raise is a personal result, not a project outcome, I accepted and rewrote around. Suggestions to add mentions of "risk management" I never actually did, or to pad the word count past 200, I rejected — padding with things that didn't happen isn't worth the risk at audit time.

AI is good at writing text that "sounds like it'll pass," but it can slip in work you never actually did. If an audit reference says "that's not what happened," the consequence is rejection or worse. I checked every suggestion against my actual work history before accepting it.

## Lining up people who can vouch for you, before an audit happens

If your application gets audited, PMI gives you 90 days from notification to submit signed verification from people who can confirm your work. Starting to look for references after you're selected leaves you racing the clock, so I lined up **at least one person per company**, someone who had directly seen the project, alongside the application itself.

My first instinct was to ask my current manager to vouch for everything at once. I dropped that — someone who never saw my earlier projects can't honestly verify them. Instead, I picked people project by project: a client-side contact from one project, former teammates from others, and my current manager only for the project they actually witnessed.

When I asked, I made a point of saying upfront:

- There's nothing to do right now — only if the application gets audited
- The signature means "I checked this and it matches what happened," not a blank endorsement
- PMI might contact them directly to confirm details
- It's fine to say no

I avoided phrasing like "just sign it" — that framing risks a signature that doesn't actually match the facts.

## Paying as a member came out cheaper

Paying the exam fee as a PMI member worked out **$111 cheaper** than paying as a non-member. Non-members pay $655 for the exam alone; members pay $405 for the exam plus $139 in dues, for $544 total. The member discount ($250) outweighs the membership fee ($139), so it was worth joining even without planning to renew. The payment flow auto-adds a local chapter fee ($50) to the cart — I removed it, since the exam discount itself comes from the global membership, not the chapter. Membership also auto-renews, so if you don't plan to continue, turn that off in myPMI.

## My biggest mistake: forgetting to resubmit for ten days

This is the part I regret most. After submitting on Dec 13, I clicked "Reopen Application" on the dashboard to review something — which quietly **reverts a submitted application back to draft**.

```mermaid
stateDiagram-v2
    state "Draft" as Draft
    state "Submitted" as Submitted
    state "Approved" as Approved
    [*] --> Draft
    Draft --> Submitted: Submit
    Submitted --> Draft: Reopen Application
    Submitted --> Approved: PMI review
```

I assumed I'd finished reviewing and left it alone, telling myself it was "in review." But a reopened application stays a draft until you click through to Submit again — it was never actually resubmitted. A week went by with no word from PMI, which is what finally made me check the dashboard and realize nothing had been submitted. I resubmitted on Dec 23, losing about ten days to my own assumption.

The dashboard button is the reliable signal here: "Continue Application" means it's still a draft, "View Application" means it's actually been submitted. Review is said to take 5-10 business days, so if a week passes with no update, check that button before assuming anything's wrong on PMI's end.

## Takeaways

- Count only non-overlapping months you actually led, and aim above 36, not right at it
- Treat AI edits as a draft to check against your real work history, not a final answer
- Line up audit references while you apply, project by project — not one person for everything
- Pay as a member; the local chapter fee is optional and skippable
- After submitting, confirm the dashboard button actually reads "View Application"

Next up is building a study plan for the March 2027 exam. I'm reusing the same approach I wrote about when [building Michinari's adaptive study plan](/HomePage/en/blog/20260903-michinari-adaptive-study-plan/) — a plan that assumes it'll slip.

## Related Posts

- [PMP Practice Exam: Only 1 Wrong Answer Was a Knowledge Gap](/HomePage/en/blog/20270106-pmp-practice-exam-decision-order/) — my analysis of the 240 practice questions I worked through after this application
- [480 Hours, One Shutdown, and a Year of Leading Two Teams](/HomePage/en/blog/20261231-2026-year-in-review/) — the year-end recap where the PMP approval first came up
- [Falling Behind Doesn't Break the Plan — Why Michinari's Exam Schedule Never Piles Up](/HomePage/en/blog/20260903-michinari-adaptive-study-plan/) — the same planning approach I'll use for exam prep
- [From Plans That Never Survive Contact With Reality to an App You Just Follow — Why I Built Michinari](/HomePage/en/blog/20260831-michinari-story/) — why certifications, reading, and work ended up in one app
