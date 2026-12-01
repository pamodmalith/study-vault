---
author:
  - Pamod Malith
type: lecture
course: WCD2
topic: JSP standard actions
date: 2026-11-24
tags:
  - jsp
  - java
  - wcd2
status: draft
---
# Day 05 - JSP Standard Actions

## Key idea (one sentence)
Standard actions are `<jsp:...>` tags the server runs at request time, so a page can forward, include and use JavaBeans without Java scriptlets.

## Main points
The actions do three jobs (full table in [[JSP Standard Actions]]):
- **Move between or reuse pages:** `<jsp:forward>`, `<jsp:include>`
- **Work with a bean:** `<jsp:useBean>` finds or creates it, `<jsp:setProperty>` writes a property, `<jsp:getProperty>` reads one
- **Pass data along:** `<jsp:param>`, written inside forward or include
- `<jsp:include>` merges at request time. The include **directive** merges at translation time ([[10-university/JIAT/WCD2/Day 03#Include Directive|Day 03]]).

## Definitions / formulas
- **id**: the name of the bean in the page. `setProperty` and `getProperty` refer to it through their `name` attribute.
- **scope**: how long the bean lives: `page`, `request`, `session` or `application` (same four scopes as [[10-university/JIAT/WCD2/Day 01|Day 01]]).
- **JavaBean**: see [[JavaBean]].

## Example
Bean saved as `com/example/User.java` ([[JavaBean]]):
```jsp
<jsp:useBean id="user" class="com.example.User" scope="request" />
<jsp:setProperty name="user" property="name" value="pamod" />
<p>Hello, <jsp:getProperty name="user" property="name" /></p>
```
TODO: run this on GlassFish and write here what the page shows.

## Questions / I don't understand yet
- What does `flush="true"` do in `<jsp:include>`? TODO
- What if two pages use `useBean` with the same `id` and `scope="session"`? (answer in [[JSP Standard Actions]])

## Summary
Standard actions do three jobs: forward/include pages, manage a JavaBean through `useBean`/`setProperty`/`getProperty`, and send parameters. They run at request time. The pair I'd mix up is include action vs include directive: the action merges when requested, the directive when translated.

## Related
- [[JSP Standard Actions]] - reference table and exam questions
- [[JavaBean]] - the object `useBean` works with
- Previous: [[10-university/JIAT/WCD2/Day 04|Day 04]]
