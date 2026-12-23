---
type: concept
area: database-systems
date: 2026-12-23
tags: [database-systems]
status: draft
source: CTEC 11533 lecture 02, slides 23-27
---
# DBMS components

## What is it? (one or two sentences)
The software parts inside a DBMS that handle queries and stored data.

## Why does it exist? What problem does it solve?
(Not from the slides) Each part takes one job between the user's request and the disk.

## How it works
- **Query processor:** turns a user query into operations the database manager can execute.
- **Database manager (DM):** central part; takes queries, examines the external and conceptual schema, calls the file manager, enforces integrity and security.
- **File manager:** manages storage files and disk space; locates the needed block and passes it to the DM. It uses access methods and does not do physical I/O itself.
- **Disk manager:** part of the OS; does all physical I/O.
- **DML preprocessor:** converts DML inside programs into host-language function calls.
- **DDL compiler:** converts schema definitions into tables of metadata.
- **Dictionary/catalog manager:** keeps the metadata.

Detailed architecture (**see slide 24**): query evaluation engine (parser, optimizer, plan executor, operator evaluator), files and access methods, buffer manager, disk space manager, transaction and lock managers (concurrency control), recovery manager, and the database (index files, data files, system catalog).

## Small example
Overview (slide 23):
```mermaid
graph TD
  U[Users / programmers] --> A[Application programs / queries]
  A --> P[Process queries / programs]
  P --> S[Access stored data]
  S <--> M[(Meta-data)]
  S <--> D[(Stored database)]
```

## Common mistakes / gotchas
- The file manager does not perform physical input/output; the disk manager does (slide 26).

## Exam questions (answer from memory, then check)
- What is the difference between the DDL compiler and the DML preprocessor?
  > [!note]- Answer
  > DDL compiler produces metadata tables from definitions. DML preprocessor turns embedded DML into function calls.

## Source
- Slides 23-27

## Related
- [[dbms-environment]] - the wider system
- [[database-users]] - who sends the queries
