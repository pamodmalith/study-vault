---
type: concept
area: database-systems
date: 2026-12-23
tags: [database]
status: draft
source: CTEC 11533 Lecture 01
---
# Database Management System (DBMS)

## What is it? (one or two sentences)
A general-purpose software package for creating and maintaining computerised databases.

## Why does it exist? What problem does it solve?
In file-based systems, data definitions sit inside application programs. A DBMS stores them separately and handles all data access.

## How it works
- **Defining:** data types, structures, constraints.
- **Constructing:** storing the data on a medium the DBMS controls.
- **Manipulating:** querying, updating, reporting.
- **Sharing:** many users and programs at once.

```mermaid
flowchart LR
    P[Application programs] --> D[DBMS] --> DB[(Database)]
```

## Small example
From slide 20: before a withdrawal, check the account balance and the daily ATM limit.

## Common mistakes / gotchas
- A DBMS is not always the right choice (slide 24).

## Exam questions (answer from memory, then check)
- Name and explain the four functions. (slide 8)
  - Answer: TODO
- Give five advantages of a DBMS. (slides 16-17)
  - Answer: TODO
- When should you not use one? (slide 24)
  - Answer: TODO

## Source
- Slides 7-9, 14-24, 41

## Related
- [[database]] - what it manages
- [[file-based-processing]] - the approach it replaces
- [[data-independence]] - a main advantage
