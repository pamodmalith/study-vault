---
author: Pamod Malith
type: lecture
course: CTEC-21523
topic: intro to data structures, ADTs, lists, stacks
date: 2026-11-19
tags:
  - dsa
  - uok
  - ctec-21523
status: draft
---
# Lecture 01 - Data Structures and ADTs

## Key idea (one sentence)

A data structure is the real way data is organised in memory; an ADT is the abstract description (values + operations) that a data structure implements.

## Concept map (what this lecture covered)

- [[data-type]] - values + operations; atomic vs structured; homogeneous vs heterogeneous (slides 11-13, 21)
- [[data-structure]] - why we need them; primitive/non-primitive, linear/non-linear, static/dynamic (slides 4-10, 17-20)
- [[adt]] - logical description of a type; core operations (slides 14-16, 22-28)
- [[list]] - ordered, dynamic; array list vs linked list (slides 29-32)
- [[stack]] - LIFO, push/pop/peek (slides 33-38)
- [[reverse-polish-notation]] - evaluating expressions with a stack (slide 39)
- TODO (write these myself): [[bag-and-set]], [[choosing-a-data-structure]] (slides 19-20, 28)

## How the concepts connect

```text
data type --(defined with no implementation)--> ADT --(implemented by)--> data structure
ADT examples: list, stack, queue, bag, set
stack --(used for)--> reverse polish notation
```

## Class exercise

Stack of max size 4, currently holding 300 (bottom) and 25. Do: push 50, push 500, peek, push 100, pop, pop, pop, pop.

Write your own answer first, then open this:

> [!question]- Answer
> 
> - push 50 -> [300, 25, 50]
> - push 500 -> [300, 25, 50, 500] (full)
> - peek -> returns 500, stack unchanged
> - push 100 -> **overflow**, nothing is added
> - pop -> removes 500
> - pop -> removes 50
> - pop -> removes 25
> - pop -> removes 300, stack is empty

## Questions / I don't understand yet

- TODO: Slides use A[1]...A[5]. In C/Java the first index is 0. Remember this when coding.
- TODO: Slide says C and C++ have built-in ADTs. What does C++ (STL) provide vs C?

## Summary

TODO: close the PDF and write this in your own words.