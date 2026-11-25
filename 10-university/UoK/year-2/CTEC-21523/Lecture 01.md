---
author:
  - Pamod Malith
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

## Main points
- **Why data structures?** They make searching, sorting, insertion, update and deletion efficient and keep programs organised.
- **Three ways to classify them**
	- Primitive (int, float, char, boolean) vs non-primitive (array, linked list, stack, queue, tree, graph, hash table)
	- Linear (array, stack, queue, linked list) vs non-linear (tree, graph)
	- Static (fixed size, e.g. array) vs dynamic (size changes at runtime)
- **Atomic vs structured types**
	- Atomic = cannot be divided (int, float, char, boolean)
	- Structured = components + rules for putting them together
	- Homogeneous (all same type, e.g. array) vs heterogeneous (mixed types, e.g. struct/record, file)
- **ADT**: defined only by its values and operations, never by how it is implemented. Code that uses an ADT only calls the operations, so you can change the implementation without touching the rest of the program.
- **ADT = logical form, data structure = physical form.** (Example: a "list" is the ADT; an array-based list or a linked list is the data structure.)
- **Core ADT operations**: add an item, remove an item, find/access an item. Extras: check empty, make empty, extract a subset.
- **How to choose a data structure** (3 steps)
	1. Work out the resource limits (space, time)
	2. List the basic operations you need (insert, delete, search)
	3. Pick the structure that fits best
- **Bag vs Set**: Bag = no order, duplicates allowed. Set = no duplicates, plus union / intersection / difference / subset.
- **List**: ordered, dynamic. Two versions: array list and linked list.
- **Stack**: all operations at the **top** only. Last-In First-Out (LIFO).
	- Operations: push, pop, peek/top, isEmpty, isFull, makeEmpty
	- Uses: compilers (matching brackets), program call stack, virtual machines, reverse polish notation

## Definitions / formulas
| Term                     | Meaning                                                        |
| ------------------------ | -------------------------------------------------------------- |
| Type                     | A class of values (e.g. Boolean: true/false)                   |
| Data type                | A type + the operations on it                                  |
| Data item                | One piece of information whose value comes from a type         |
| Simple vs aggregate item | No sub-parts (an int) vs several parts (a bank account record) |
| ADT                      | Type + operations; says nothing about implementation           |
| Data structure           | The physical implementation of an ADT                          |

## Example
Stack trace (try drawing it on paper first):
`Push(A)`, `Push(B)`, `Push(C)`, `Pop()`, `Pop()`

Reverse Polish Notation `5 3 + 6 *` using a stack:
- push 5, push 3
- `+` -> pop 3 and 5, push 8
- push 6
- `*` -> pop 6 and 8, push 48

Now do `5 3 6 * +` yourself. (Compare with `5 + 3 * 6`.)

## Exercise from the slides
Stack of max size 4, currently holding 300 (bottom) and 25. Do: push 50, push 500, peek, push 100, pop, pop, pop, pop.

Write your own answer, then open this:

> [!question]- Answer
> - push 50 -> [300, 25, 50]
> - push 500 -> [300, 25, 50, 500] (now full)
> - peek -> returns 500, stack unchanged
> - push 100 -> **overflow**, stack is full, nothing is added
> - pop -> removes 500
> - pop -> removes 50
> - pop -> removes 25
> - pop -> removes 300, stack is now empty

## Questions / I don't understand yet
- TODO: The slide says lists allow random access. Is that true for a linked list too? (Think: how do you reach the 5th node?)
- TODO: A stack's storage can be an array or linked nodes. When would I pick each?
- TODO: Slide examples use A[1]...A[5]. In C/Java the first index is 0. Remember this when coding.
- TODO: Slide says C and C++ have built-in ADTs. Check what C++ actually provides (STL) vs C.

## Summary
TODO: close the PDF and write this in your own words.

## Related
- [[adt]]
- [[stack]]