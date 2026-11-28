---
type: concept
area: dsa
date: 2026-11-25
tags: [dsa, ctec-21523]
status: draft
source: "[[Lecture 01]]"
---
# reverse-polish-notation

## What is it? (one or two sentences)
Writing an expression with the operator **after** its operands (postfix). `(5 + 3) * 6` becomes `5 3 + 6 *`.

## Why does it exist? What problem does it solve?
It needs no brackets and no precedence rules, so a calculator or virtual machine can evaluate it with a simple [[stack]].

## How it works
Read left to right:
1. Number -> push it.
2. Operator -> pop two numbers, apply the operator, push the result.
3. At the end the single value on the stack is the answer.

## Small example
`5 3 + 6 *`
- push 5, push 3 -> [5, 3]
- `+` -> pop 3 and 5, push 8 -> [8]
- push 6 -> [8, 6]
- `*` -> pop 6 and 8, push 48 -> [48]

## Common mistakes / gotchas
- For `-` and `/` the order matters: the first number popped is the **right** operand. `8 2 -` is 8 - 2, not 2 - 8.
- `5 + 3 * 6` becomes `5 3 6 * +` (multiply first), which gives 23.

## Exam questions (answer from memory, then check)
- Evaluate `2 3 4 * +` with a stack, showing each step.
  - Answer: TODO
- Convert `(5 + 3) * 6` and `5 + 3 * 6` to postfix.
  - Answer: TODO

## Source
- [[Lecture 01]] slide 39

## Related
- [[stack]] - the structure used to evaluate it
