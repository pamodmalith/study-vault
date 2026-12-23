---
type: concept
area: database-systems
date: 2026-12-23
tags: [database-systems]
status: draft
source: CTEC 11533 lecture 02, slides 9-12
---
# Database users

## What is it? (one or two sentences)
The people who design, build, manage and use a database.

## Why does it exist? What problem does it solve?
(Not from the slides) Splitting the roles shows who is responsible for what.

## How it works
- **Logical designers:** identify entities, attributes, relationships and constraints.
- **Conceptual designers:** work independently of the DBMS, programs, languages and physical details.
- **Physical designers:** decide how the design is realized: tables, integrity constraints, storage structures, access methods, security. Must know the target DBMS well.
- **Business analysts:** find end-user requirements. **Application programmers:** implement them.
- **Naive end users:** unaware of the DBMS; use menus and special programs.
- **Sophisticated end users:** know the DBMS; may use SQL or write their own programs.
- **DA:** planning, standards, policies, conceptual/logical design.
- **DBA:** physical design and implementation, security, integrity, maintenance, performance. More technical than the DA.

## Small example
A supermarket checkout assistant is a naive user (slide 11).

## Common mistakes / gotchas
- (Not from the slides) Do not mix up DA (planning and policy) with DBA (technical).

## Exam questions (answer from memory, then check)
- Compare the DA and the DBA.
  > [!note]- Answer
  > DA manages the data resource and conceptual/logical design. DBA handles physical design, security, integrity and performance.

## Source
- Slides 9-12

## Related
- [[database-design-process]] - what designers do
- [[dbms-environment]] - people are one of its parts
