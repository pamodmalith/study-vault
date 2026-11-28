---
type: concept
area: dsa
date: 2026-11-25
tags: [dsa, ctec-21523]
status: draft
source: "[[Lecture 01]]"
---
# data-type

## What is it? (one or two sentences)
A set of values plus the operations allowed on those values. Example: Boolean has the values true/false and the operations and/or/not.

## Why does it exist? What problem does it solve?
It says which values are valid and which operations make sense, so a program can't, for example, "divide" a name by a date.

## How it works
- **Type** = a class of values. **Data type** = a type + its operations. **Data item** = one actual value from a type (0 is a member of Boolean).
- **Atomic (primitive)**: cannot be divided. int, float, char, boolean.
- **Structured (derived / collection)**: made of components + rules for putting them together. Array, struct/record, file, pointer.
  - **Homogeneous**: all components have the same type (an int array).
  - **Heterogeneous**: components can differ (a Student record: ID, name, age).
- **Simple data item** has no sub-parts (an int). **Aggregate data item** has several parts (a bank account record).

## Small example
- `[10, 25, 4, 10, 12]` -> structured, homogeneous (all int)
- `1234 | Nimal | 43` -> structured, heterogeneous (int, string, int)

## Common mistakes / gotchas
- "Type" is only the values; "data type" also includes the operations.
- Array = homogeneous. Struct/record = heterogeneous.

## Exam questions (answer from memory, then check)
- Define "data type".
  - Answer: TODO
- Compare atomic and structured data types with examples.
  - Answer: TODO
- Homogeneous vs heterogeneous: give one example of each.
  - Answer: TODO

## Source
- [[Lecture 01]] slides 11-13, 21

## Related
- [[adt]] - an ADT is a data type described without any implementation
- [[data-structure]] - structured types are the building material of data structures
