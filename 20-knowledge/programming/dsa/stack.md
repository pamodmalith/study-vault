---
type: concept
area: dsa
date: 2026-11-25
tags: [dsa, ctec-21523]
status: draft
source: "[[Lecture 01]]"
---
# stack

## What is it? (one or two sentences)
A list where items are added and removed at **one end only**, the top. The last item in is the first one out (LIFO, also called FILO).

## Why does it exist? What problem does it solve?
Many tasks need "undo the most recent thing first": matching brackets in a compiler, the program call stack, evaluating arithmetic in a virtual machine, searching solution paths in AI.

## How it works
- **push** = add on top. **pop** = remove from top. **peek/top** = look at the top without removing.
- Also: isEmpty, isFull, makeEmpty.
- You can't reach a middle item without popping the ones above it, and you can't insert in the middle.
- Storage: an array (vertical) or linked nodes.

## Small example
Push A, push B, push C, pop -> C comes out, pop -> B comes out, A is left.

## Common mistakes / gotchas
- Push on a full stack = overflow. Pop on an empty stack = underflow.
- peek does not remove the item.

## Exam questions (answer from memory, then check)
- What is LIFO? Trace: push 1, push 2, push 3, pop, push 4, pop. What is left?
  - Answer: TODO
- Give three applications of a stack.
  - Answer: TODO
- Max size 3, stack is empty. Push 7, 8, 9, 10. What happens at the last push?
  - Answer: TODO

## Source
- [[Lecture 01]] slides 33-38 (see the class exercise there)

## Related
- [[adt]] - stack is an ADT
- [[list]] - a stack is a restricted list
- [[reverse-polish-notation]] - the classic stack application
