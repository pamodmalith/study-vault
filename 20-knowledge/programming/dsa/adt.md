---
type: concept
area: dsa
date: 2026-11-25
tags: [dsa, ctec-21523]
status: draft
source: "[[Lecture 01]]"
---
# adt

## What is it? (one or two sentences)
An Abstract Data Type describes a type only by its values and the operations on it. It says nothing about how it is implemented.

## Why does it exist? What problem does it solve?
The rest of a program (maybe millions of lines) only calls the operations, so it is isolated from the implementation. To change the implementation you only re-implement the operations, not the whole program.

## How it works
- ADT = **logical form**. [[data-structure]] = **physical form** that implements it.
- Every ADT collection should offer: add an item, remove an item, find/retrieve an item. Extras: check empty, make empty, extract a subset.
- Called "abstract" because only the operations are specified first; implementation details come later.
- Examples: [[list]], [[stack]], queue, deque, tree, graph, bag, set.
- Real-world models: graph = airline routes, queue = customers in a line, stack = pile of plates.

## Small example
ADT "list of integers": insert at the end, print in order, return true if a value is in the list, delete at a position.
Physical forms: array-based list or linked list.

## Common mistakes / gotchas
- Don't mix them up: ADT = what it does. Data structure = how it is built.
- An integer with its operations is an ADT; the C `int` variable is its physical form.

## Exam questions (answer from memory, then check)
- What is an ADT? Why is it called "abstract"?
  - Answer: TODO
- Difference between an ADT and a data structure, with an example.
  - Answer: TODO

## Source
- [[Lecture 01]] slides 14-16, 22-28

## Related
- [[data-type]] - ADT is a data type with the implementation hidden
- [[data-structure]] - implements an ADT
- [[list]], [[stack]] - examples of ADTs
