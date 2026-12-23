---
type: concept
area: database-systems
date: 2026-12-23
tags: [database-systems]
status: draft
source: CTEC 11533 lecture 02, slides 8 and 13-20
---
# Database design process

## What is it? (one or two sentences)
Six steps that take user needs to an implemented, secured database.

## Why does it exist? What problem does it solve?
Without planning, a database may hold unneeded data, miss data for reports, respond slowly, give incorrect or inconsistent results, or fail to handle changing requirements.

## How it works
```mermaid
graph TD
  A[1 Requirements analysis] --> B[2 Conceptual design]
  B --> C[3 Logical design]
  C --> D[4 Schema refinement]
  D --> E[5 Physical design]
  E --> F[6 Security design]
```
1. **Requirements:** find data objects, their information, relationships, transactions, and performance, security and implementation constraints. Gather by reviewing documents, interviewing users and reviewing existing systems.
2. **Conceptual:** high-level (semantic) model, e.g. ER.
3. **Logical:** choose the DBMS and data model; convert the conceptual schema, e.g. to relational.
4. **Refinement:** fix problems such as redundancy.
5. **Physical:** consider performance; improve the schema and create indexes.
6. **Security:** identify user groups and give each only the access needed.

## Small example
Bank customer data (slide 20): customer reads; teller reads and does limited updates; manager reads and updates.

## Common mistakes / gotchas
- (Not from the slides) ER belongs to step 2; tables belong to step 3.

## Exam questions (answer from memory, then check)
- Name the six steps in order.
  > [!note]- Answer
  > Requirements, conceptual, logical, refinement, physical, security.
- Give three ways to gather requirements.
  > [!note]- Answer
  > Existing documents, end-user interviews, existing automated systems.

## Source
- Slides 8, 13-20

## Related
- [[types-of-data-models]] - models used in steps 2 and 3
- [[database-users]] - who does the design
