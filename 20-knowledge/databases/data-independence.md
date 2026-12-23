---
type: concept
area: database-systems
date: 2026-12-23
tags: [database]
status: draft
source: CTEC 11533 Lecture 01
---
# Data Independence

## What is it? (one or two sentences)
The ability to change a lower level of the database without affecting the level above.

## Why does it exist? What problem does it solve?
It avoids rewriting programs when the structure or storage changes.

## How it works
- **Logical:** change the conceptual schema without changing external schemas or programs. Example: adding or removing entities, attributes or relationships.
- **Physical:** change the internal schema without changing the conceptual schema. Example: new storage device, different access method, modified index.

```mermaid
flowchart TB
    E[External schemas] ---|logical data independence| C[Conceptual schema]
    C ---|physical data independence| I[Internal schema]
```
*Full diagram: slide 38.*

## Small example
**Added:** adding an index on `student_id` speeds up searches, but the queries stay the same.

## Common mistakes / gotchas
- **Added:** removing something a view actually uses will still affect that view. Independence covers users who do not depend on the changed part.

## Exam questions (answer from memory, then check)
- Differentiate logical and physical data independence, with examples. (slides 39-40)
  - Answer: TODO

## Source
- Slides 18, 37-40

## Related
- [[three-schema-architecture]] - provides the separation
- [[file-based-processing]] - lacks this independence
