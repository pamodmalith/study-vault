---
type: concept
area:
date: 2026-11-29
tags: []
status: draft
source: "[[10-university/JIAT/WCD2/Day 05|Day 05]]"
---
# JSP Standard Actions

## What is it? (one or two sentences)
**JSP standard actions** are XML-syntax `<jsp:...>` tags that execute at **request time** on the server to control flow, include resources dynamically, and work with JavaBeans.

## Why does it exist? What problem does it solve?
They replace raw Java scriptlets with readable XML tags that fit naturally inside HTML/JSP pages.

## How it works
| Action              | Job                                                          | Key attributes              | Depends on / trap                                                                                                            |
| ------------------- | ------------------------------------------------------------ | --------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `<jsp:forward>`     | forwards the request and response to another resource.       | `page`                      |                                                                                                                              |
| `<jsp:include>`     | inserts the file at the time the page is requested.          | `page`                      | the **include directive** from [[10-university/JIAT/WCD2/Day 03#Include Directive\|Day 03]] is include file at compile time. |
| `useBean`           | Looks for a bean by `id` in a scope; creates it if not found | `id`, `class`, `scope`      | `setProperty`/`getProperty` refer back to it, so their `name` must equal this `id`                                           |
| `<jsp:setProperty>` | sets values to javabean `property`                           | `name`, `property`, `value` |                                                                                                                              |
| `<jsp:getProperty>` | gets value from `name` javabean `property`                   | `name`, `property`          |                                                                                                                              |
| `<jsp:param>`       | Sets the parameter value.                                    | `name`, `value`             | It is used in `forward` and `include` mostly.                                                                                |

## Small example
```java
<jsp:forward page = "URL" />
<jsp:include page = "relative URL" flush = "true" />
```

```java
<jsp:useBean id="user" class="com.User" scope="request" />
<jsp:setProperty name="user" property="name" value="pamod" />
<p>Hello, <jsp:getProperty name="user" property="name" /></p>
```
## Common mistakes / gotchas
- in `<jsp:useBean>` forget to add id field which is essential to set/get attributes bye `name` attribute.

## Exam questions (answer from memory, then check)

###### Include action vs directive
|                                                  | `<%@ include %>`                                                      | `<jsp:include>`                                                                                |
| ------------------------------------------------ | --------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| When is the file merged?                         | at compile time                                                       | at request time                                                                                |
| What happens if the included file changes later? | Changes are **not reflected** unless the main JSP page is recompiled. | Changes are **automatically reflected** on the next request without recompiling the main page. |
| Syntax                                           | `<%@ include file="relativeURL" %>`                                   | `<jsp:include page="relativeURL" />`                                                           |

- What if two pages use `useBean` with the same `id` and `scope="session"`?
- Why must `name` in `setProperty` match `id` from `useBean`?

## Source
- [[10-university/JIAT/WCD2/Day 05|Day 05]]

## Related
- [[JavaBean]] - what is javabean