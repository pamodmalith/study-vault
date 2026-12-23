---
type: concept
area: database-systems
date: 2026-12-23
tags: [database]
status: draft
source: CTEC 11533 Lecture 01
---
# Three-Schema Architecture (ANSI-SPARC)

## What is it? (one or two sentences)
A framework that describes a database at three levels: external, conceptual and internal.

## Why does it exist? What problem does it solve?
It hides storage details, lets users have different views of shared data, and supports program-data independence.

## How it works
- **External:** each user's view of the relevant part. May show different date formats or derived values such as age.
- **Conceptual:** the whole logical structure: entities, attributes, relationships, constraints, security. No storage details.
- **Internal:** physical storage: file organisation, indexes, compression, encryption.
- **Mappings:** the DBMS translates between levels (external/conceptual, conceptual/internal).
- Schema information is kept in the system catalog.

```mermaid
flowchart TB
    E1[External view 1] <--> C[Conceptual schema]
    E2[External view 2] <--> C
    C <--> I[Internal schema]
    I --> S[(Stored database)]
```
*Full diagram: slide 28.*

## Small example
> **Diagram, see slides 33 and 35:** one STAFF record at all three levels. View 1 shows `age`, the conceptual level holds `DOB`, and the internal level is a C `struct` with indexes.

## Common mistakes / gotchas
- **Added:** do not confuse this with three-tier application architecture, despite the title on slide 32.

## Exam questions (answer from memory, then check)
- Draw and label the three levels and two mappings. (slide 28)
  - Answer: TODO
- What does each level describe? (slides 29-31)
  - Answer: TODO

## Source
- Slides 26-36

## Related
- [[data-independence]] - what the levels make possible
- [[20-knowledge/databases/database-management-system]] - performs the mappings
