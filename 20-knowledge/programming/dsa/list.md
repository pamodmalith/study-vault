---
type: concept
area: dsa
date: 2026-11-25
tags: [dsa, ctec-21523]
status: draft
source: "[[Lecture 01]]"
---
# list

## What is it? (one or two sentences)
An ordered sequence of items that can grow or shrink during its life (a dynamic structure). Example: a shopping list.

## Why does it exist? What problem does it solve?
It keeps items in order while allowing insertion and deletion at the front, the rear or any position.

## How it works
- Operations: first, last, insert, delete, retrieve, count, empty, checkEmpty, checkFull.
- Each item has a position in the list.
- Two implementations ([[adt]] vs [[data-structure]]):
  - **Array list**: items stored in an array.
  - **Linked list**: nodes, each pointing to the next; first = front, last = rear.
- Where linked lists are used: implementing stacks and queues, adjacency lists for graphs, free-block lists in memory allocation, directories of names, linked allocation of files on disk.

## Small example
Linked list: `[data|next] -> [data|next] -> [data|next] -> [data|null]`

## Common mistakes / gotchas
- TODO: the slide says "random access is possible". Is that true for a linked list? Think about how you reach the 5th node. Write the answer here.

## Exam questions (answer from memory, then check)
- Name two implementations of the list ADT and give one advantage of each.
  - Answer: TODO
- Give three applications of linked lists.
  - Answer: TODO

## Source
- [[Lecture 01]] slides 29-32

## Related
- [[adt]] - list is an ADT
- [[stack]] - can be built on a linked list
