---
type: concept
area: database-systems
date: 2026-12-23
tags: [database]
status: draft
source: CTEC 11533 Lecture 01
---
# File-Based Processing

## What is it? (one or two sentences)
An obsolete approach where a set of application programs each defines and manages its own data files.

## Why does it exist? What problem does it solve?
It is the traditional way to store and process data in computer files. The slides call it inadequate.

## How it works
- Terms: data, field, record, file.
- Each program contains its own file definitions and handling routines.
- Changing a file structure means changing every program that uses it (program-data dependence).

## Small example
> **Diagram, see slide 12:** departments keep separate, partly duplicated files.

**Added:** if a customer's address changes in one department's file but not another's, the data becomes inconsistent.

## Common mistakes / gotchas
Limitations (slide 13):
- Redundancy and inconsistency
- Inflexibility and limited sharing
- Poor enforcement of constraints and standards
- Extensive program maintenance
- Only password security

## Exam questions (answer from memory, then check)
- List the limitations of the file-based approach. (slide 13)
  - Answer: TODO
- What is program-data dependence? (slide 12)
  - Answer: TODO

## Source
- Slides 10-14

## Related
- [[20-knowledge/databases/database-management-system]] - solves these limitations
- [[data-independence]] - the opposite of program-data dependence
