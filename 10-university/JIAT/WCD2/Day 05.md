---
author:
  - Pamod Malith
type: lecture
course: WCD2
topic:
date: 2026-11-24
tags:
  - jsp
  - java
  - wcd2
status: draft
---
## Key idea (one sentence)
**JSP standard actions** are XML-syntax `<jsp:...>` tags that execute at **request time** on the server.
## Main points
- Some common [[JSP Standard Actions]] such as `<jsp:forward>`, `<jsp:include>`.
- The `<jsp:useBean>` Action locates an existing [[JavaBean]] in a specified scope or instantiates a new one if it does not exist.
## Definitions / formulas
- Common Attributes in `<jsp:useBean>`
	- Id attribute
		- The id attribute uniquely identifies the Action element, and allows the action to be referenced inside the JSP page. If the Action creates an instance of an object, the id value can be used to reference it through the implicit object PageContext.
	- Scope attribute
		- This attribute identifies the lifecycle of the bean object. The id attribute and the scope attribute are directly related, as the scope attribute determines the lifespan of the object associated with the id. The scope attribute has four possible values: `page`, `request`, `session`, and `application`.

## Example
```java
<jsp:forward url = "URL" />
```

## Questions / I don't understand yet
- TODO

## Summary
As a summary JSP Standard Actions used to get things easy and keep code clean without clutter with html.

## Related
- [[JavaBean]] - what is JavaBean
