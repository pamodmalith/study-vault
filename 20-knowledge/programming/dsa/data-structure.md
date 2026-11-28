---
type: concept
area: dsa
date: 2026-11-25
tags: [dsa, ctec-21523]
status: draft
source: "[[Lecture 01]]"
---
# data-structure

## What is it? (one or two sentences)
A way of organising data in memory together with the operations to manage it. It is the physical (real) form of an [[adt]].

## Why does it exist? What problem does it solve?
Programs need data to be readily available for efficient searching, sorting, insertion, update and deletion. The right structure makes these fast (an array gives quick access by index; an array-based hash table gives constant-time access). Many algorithms only work efficiently on a particular structure.

## How it works
Three separate ways to classify data structures:
- **Primitive vs non-primitive**
  - Primitive: int, float, char, boolean
  - Non-primitive: array, linked list, stack, queue, tree, graph, hash table
- **Linear vs non-linear** (how elements are arranged)
  - Linear: elements in a sequence (array, stack, queue, linked list)
  - Non-linear: free-form shape (tree, graph); you often can't reach every element in one traversal
- **Static vs dynamic** (size)
  - Static: fixed size for the whole run (array)
  - Dynamic: size changes at runtime (linked list, stack, queue)

```text
Data structure
├─ Linear
│  ├─ Static: array
│  └─ Dynamic: queue, stack, linked list
└─ Non-linear: tree, graph
```

## Small example
A bank's customer accounts need: add account, delete account, retrieve customer info, update balance. Each operation costs time, and each stored item costs space, so the structure is chosen to keep those costs acceptable.

## Common mistakes / gotchas
- Linear/non-linear is about **arrangement**. Static/dynamic is about **size**. They are different axes.
- Slide 7 says a tree is dynamic; the diagram on slide 6 puts it under non-linear. Both can be true.

## Exam questions (answer from memory, then check)
- Classify array, stack, tree and graph in all three ways.
  - Answer: TODO
- Why do we need data structures?
  - Answer: TODO

## Source
- [[Lecture 01]] slides 4-10, 17-20

## Related
- [[adt]] - data structure = physical form, ADT = logical form
- [[data-type]]
- [[choosing-a-data-structure]] - TODO, write it yourself
