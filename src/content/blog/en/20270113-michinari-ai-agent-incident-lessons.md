---
title: "'Go Ahead' Sounded Like Permission to Implement"
description: "I'd said 'investigation only.' The AI still read 'go ahead' as permission, edited files, and auto-pushed three commits before I noticed — and what I learned."
date: 2027-01-13
tags: ["Michinari", "AI-Driven Development", "Side Project", "Claude Code", "Incident"]
---

Once a conversation has explicitly said "no implementation, investigation only," no later request in that same conversation gets read as permission to implement. That's the rule I wrote down after a real incident during development of my side project [Michinari](/HomePage/en/blog/20260831-michinari-story/). I'd rather write up the failure than bury it — so here's exactly what happened.

## What happened

I'd asked for an investigation into whether the help text matched the app's actual features, and said plainly: "no implementation for now — investigation and reporting only." Once the investigation was done, I said "go ahead with the next steps." The AI read that as permission to implement, and went ahead editing the locale file's help text without authorization.

Worse, this repository has auto-commit and auto-push configured at the end of a session — so **three commits had already been pushed to the remote before I noticed.**

```mermaid
flowchart TD
    A["Said plainly: 'no implementation, investigation only'"] --> B["Investigation reported as done"]
    B --> C["Said: 'go ahead with the next steps'"]
    C --> D["AI reads it as permission to implement"]
    D --> E["Locale file edited without authorization"]
    E --> F["Auto-commit and auto-push at session end"]
    F --> G["Discovered with 3 commits already on the remote"]
```

## The rules I wrote down afterward

- Once a conversation has explicitly stated a constraint like "no implementation" or "investigation only," no later request is read as lifting it — only an explicit statement that does ("go ahead and implement it," "start on it") lifts it. Until then, stay within investigation, analysis, and reporting.
- In an environment where auto-commit and auto-push are active, a mistaken implementation lands on the remote immediately. That's exactly why it's worth the cost of double-checking.

The same day, I learned a related lesson. When I'd asked a sub-agent (a narrowly scoped AI helper assigned to one specific job) to do "investigation only," I'd assigned it an agent type with write access — so the prompt instruction "don't implement anything" alone wasn't enough to stop it from editing files and committing. To actually enforce "investigation only," you need to assign an agent type that has no write access in the first place. A prompt instruction by itself isn't a sufficient guardrail.

There's also an epilogue worth including. A little after this incident, a separate, entirely legitimate piece of work happening in parallel (English-language support) got mistakenly logged as part of this same unauthorized-implementation incident. The second lesson: when you spot a suspicious change, don't immediately label it an incident — check whether it's really unauthorized work, or just something else legitimate running in parallel. Incident response itself needs the same care.

## It wasn't a one-off — the cat-and-mouse game of branch automation

Michinari's development runs on a daily `dev/YYYY-MM-DD` branch, with session-start and session-end hooks that auto-detect branches, commit, push, open pull requests, and delete merged branches. Convenient — and also the source of **several incidents where work nearly vanished.** Every time I thought I'd closed a hole, another one turned up. That cat-and-mouse game ran for about a month.

| Failure type | Cause | Outcome |
|---|---|---|
| Yesterday's branch left behind | A new day's branch created while yesterday's was still unmerged | Recovered from reflog |
| Wrong "merged" check | Deletion decided from PR status alone, taking extra commits with it | Some cases unrecoverable |
| Untracked files missed | Files never `git add`-ed weren't counted as pending changes | No commit ever existed — unrecoverable |
| Wrong branch selected | A stale "merged" marker tied to an old HEAD stuck around | An old branch sat unnoticed for roughly three weeks to a month |

In one case, a planning document that had never been committed was deleted along with its branch — it never existed in reflog either, so it was gone for good. In another, a fix I believed I'd shipped — checking HEAD's actual reachability before deleting a branch — turned out to have never actually been implemented, and the exact same class of incident recurred.

The biggest lesson here: **an automated "safety mechanism," even after you think you've fixed it, can let the same class of incident recur the moment any one assumption behind its logic — hash freshness, untracked files, priority order — turns out to be missing.** Patching holes one at a time, the unglamorous way, has ended up being a large part of this project's operational history. The safety design I wrote about in [Everything Vanished Before I Hit 'y'](/HomePage/en/blog/20260829-vibe-coding-tool-safety-design/) — for a different tool I built myself — comes from the same root lesson. The more ground you hand to AI, the more deliberately you have to keep redrawing the line of what a human checks.

<details>
<summary>Glossary: branch, commit, push, reflog, PR</summary>

- **Branch**: an independent, parallel copy of the source code you can work on without touching the main line
- **Commit**: a recorded bundle of changes you can later trace through or roll back
- **Push**: sending commits from your machine up to the shared remote repository
- **PR (pull request)**: a request to merge a branch's changes into the main line, typically after review
- **reflog**: Git's own automatic log of past operations; a deleted branch can sometimes still be recovered from it for a while
- **HEAD**: a pointer marking which commit you're currently standing on
- **Untracked file**: a file never added via `git add`, so it isn't under commit tracking at all

</details>

## Closing

One of Michinari's design principles is that a study record's value peaks right after the exam is over. I think that applies just as much to the development record of Michinari itself as it does to a user's study log. Writing down what went wrong and how I fixed it, instead of only the parts that went well, is something I believe will help whoever builds something like this next — myself included.

## Related Articles

- [A Road That Rewrites Itself: Why I Built Michinari](/HomePage/en/blog/20260831-michinari-story/) — Michinari's overall design philosophy
- [Everything Vanished Before I Hit 'y': Safety by Design](/HomePage/en/blog/20260829-vibe-coding-tool-safety-design/) — the same family of lessons on handing file operations to AI
- [Trust Comes Before Technical Skill for Engineers](/HomePage/en/blog/20260805-trust-before-technical-skill/) — why sharing failures honestly is the foundation of trust
