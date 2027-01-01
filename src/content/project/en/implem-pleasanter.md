---
title: "Major Manufacturer — Pleasanter Rollout, Ops & Growth"
description: "Replaced manual-heavy management work with the no-code platform Pleasanter, delivering business efficiency. Owned end-to-end from requirements to operations."
period: "January 2023 - April 2025"
role: "SE"
company: "Company B"
contractType: employee
tags: ["C#", "HTML", "CSS", "JavaScript", "PostgreSQL", "AWS", "Linux"]
order: 20
---

## Project Overview

Project to replace a major manufacturer's traditionally manual-heavy management work with the in-house product Pleasanter, driving business efficiency and freeing up effort for higher-value work. I owned it end-to-end from requirements through operations, and the engagement grew to 4x its original 7-member scope on the strength of the trust I built.

**Project size**: 7 members (grew to roughly 4x at peak)

```mermaid
flowchart LR
    A[Requirements] --> B["Design & development<br/>(server / client)"]
    B --> C[Testing]
    C --> D[Operations]
    D -.Trust led to reinvestment.-> A
```

## Responsibilities

- Designed and implemented both the server side (C#) and client side (HTML / CSS / JavaScript)
- Owned the engagement consistently from planning through development and operations
- Customer-facing communication and external vendor management
- Selected the API invocation approach (chose external API calls over Pleasanter's extended SQL, for security)
- Investigated and resolved an application error rooted in PostgreSQL SEQUENCE behavior, then improved the operations procedure

## Results

| Achievement | Detail |
|---|---|
| Project scale ×4 | Expanded the engagement from roughly 1 person-month to about 4 person-months of billed scope |
| Earned trust | Built consensus and trust with stakeholders, leading to ongoing customer confidence |
| Fast incident resolution | Identified a PostgreSQL SEQUENCE primary-key uniqueness violation through self-acquired knowledge and resolved it quickly |

## Related pages

- [Pleasanter Unit Test Implementation in C#](/HomePage/en/project/implem-unittest/) — Another engagement at the same client that owned QA for this same Pleasanter platform
- [Full Sales-Ops Automation with Power Automate](/HomePage/en/project/implem-rpa/) — A parallel automation project running at the same client
- [Invoicing System Build-Out on Power Platform](/HomePage/en/project/lts-power-platform/) — Another DX project built around a no-code platform

<details>
<summary>Glossary</summary>

- **Pleasanter**: a Japanese-made no-code platform for building business systems without writing code. Used here to replace manual management work
- **SE (Systems Engineer)**: a role involved across the whole system lifecycle, from requirements and design through development and operations
- **C# / HTML, CSS, JavaScript**: programming languages. C# handles server-side logic; HTML/CSS/JavaScript handle the browser-side screens and interactions
- **PostgreSQL**: a database product used to store and manage data
- **Extended SQL / API calls**: two ways systems exchange data. Extended SQL issues commands directly to the database; API calls go through a safer, more controlled interface — chosen here for security
- **SEQUENCE / primary key**: a SEQUENCE auto-generates incrementing numbers for new records; a primary key uniquely identifies each record. A duplicate number triggers a "primary-key uniqueness violation"

</details>
