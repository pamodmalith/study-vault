---
type: concept
area: database-systems
date: 2026-12-23
tags: [database-systems]
status: draft
source: CTEC 11533 lecture 02, slides 4-6
---
# Types of data models

## What is it? (one or two sentences)
Two groups: high-level conceptual models and record-based logical models.

## Why does it exist? What problem does it solve?
Conceptual models are close to how people see data. Logical models are still understandable but closer to how the computer stores it.

## How it works
- **Conceptual:** e.g. ER model. Data is shown as real-world objects (entities). See **slide 4** for the vehicle ER diagram.
- **Hierarchical:** a tree; each branch is a set of related records.
- **Network:** data as record types. See **slide 6** for the diagram.
- **Relational:** data as relations (tables). See **slide 6** for the linked tables.
- **Object-oriented:** named on slide 5, not explained.

## Small example
Hierarchical model (slide 6):
```mermaid
graph TD
  Companies --> Invoices --> Payments
  Companies --> Contacts
  Contacts --> Letters
  Contacts --> Faxes
  Contacts --> Emails
```

## Common mistakes / gotchas
- (Not from the slides) The ER model is conceptual; the relational model is logical.

## Exam questions (answer from memory, then check)
- How does each of the hierarchical, network and relational models represent data?
  > [!note]- Answer
  > Tree structure; record types; relations/tables.

## Source
- Slides 4, 5, 6

## Related
- [[data-model]] - the general idea
- [[database-design-process]] - ER is used in step 2, relational in step 3
