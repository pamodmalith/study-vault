---
type: concept
area: programming
date: 2026-11-29
tags:
  - java
  - jsp
status: draft
source: "[[10-university/JIAT/WCD2/Day 05|Day 05]]"
---
# JSP Standard Actions

## What is it? (one or two sentences)
**JSP standard actions** are XML-syntax `<jsp:...>` tags that execute at **request time** on the server to control flow, include resources dynamically, and work with JavaBeans.

## Why does it exist? What problem does it solve?
Each action replaces Java code you'd otherwise put in a scriptlet: `forward`/`include` replace `RequestDispatcher` code, and the bean actions replace `new` plus `getAttribute`/`setAttribute`." Your old sentence ("replace scriptlets") was too broad. It's the _reason_ each tag exists that you want.

## How it works
| Action              | Job                                                      | Key attributes              | Depends on / trap                                                                                                      |
| ------------------- | -------------------------------------------------------- | --------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `<jsp:forward>`     | Forwards request and response to another resource        | `page`                      | Server-side: the browser's address bar keeps the _original_ URL. Attribute is `page`, not `url`.                       |
| `<jsp:include>`     | Inserts a file when the page is requested                | `page`                      | Not the include directive, which merges at translation ([[10-university/JIAT/WCD2/Day 03#Include Directive\|Day 03]]). |
| `<jsp:useBean>`     | Finds a bean by `id` in a scope, creates it if not found | `id`, `class`, `scope`      | `class` needs the full package name. `name` in the next two actions must equal this `id`.                              |
| `<jsp:setProperty>` | Sets a bean property                                     | `name`, `property`, `value` | The bean must be declared above it with `useBean`. `property="name"` calls `setName`.                                  |
| `<jsp:getProperty>` | Prints a bean property into the page                     | `name`, `property`          | Prints the value, it doesn't return it. Calls `getName`.                                                               |
| `<jsp:param>`       | Sends a name/value parameter                             | `name`, `value`             | Written _inside_ `forward` or `include`.                                                                               |
## Include action vs directive
|                                                  | `<%@ include %>`                                                      | `<jsp:include>`                                                                                |
| ------------------------------------------------ | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| When is the file merged?                         | at compile time                                                       | at request time                                                                                |
| What happens if the included file changes later? | Changes are **not reflected** unless the main JSP page is recompiled. | Changes are **automatically reflected** on the next request without recompiling the main page. |
| Syntax                                           | `<%@ include file="relativeURL" %>`                                   | `<jsp:include page="relativeURL" />`                                                           |

## Small example
```java
<jsp:forward page="result.jsp" />

<jsp:include page="header.jsp">
    <jsp:param name="title" value="Home" />
</jsp:include>

<jsp:useBean id="user" class="com.example.User" scope="request" />
<jsp:setProperty name="user" property="name" value="pamod" />
<p>Hello, <jsp:getProperty name="user" property="name" /></p>
```
## Common mistakes / gotchas
- `id` on `useBean` doesn't match `name` in `setProperty`/`getProperty` → the bean can't be found.
- Writing `url=` instead of `page=` in `forward`.
- Using `class="User"` instead of the full `com.example.User`.

## Exam questions (answer from memory, then check)

- Define a JSP standard action. Name its three jobs. Answer: TODO
- Compare the include directive and the include action. Answer: TODO
- This line fails: `<jsp:forward url="a.jsp" />`. Why? Answer: TODO
- What happens if two pages use `useBean` with the same `id` and `scope="session"`? Answer: TODO
- Why must `name` in `setProperty` equal `id` in `useBean`? Answer: TODO
## Source
- [[10-university/JIAT/WCD2/Day 05|Day 05]]
## Related
- [[JavaBean]] - what is javabean
- [[10-university/JIAT/WCD2/Day 03#Include Directive|Day 03]] and [[10-university/JIAT/WCD2/Day 01|Day 01]] (scopes)