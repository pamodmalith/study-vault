---
type: concept
area: programming
date: 2026-11-29
tags: [java, jsp, wcd2]
status: draft
source: "[[10-university/JIAT/WCD2/Day 05|Day 05]]"
---
# JavaBean

## What is it? (one or two sentences)
A **JavaBean** is a reusable, standard Java class that follows specific design conventions so other tools and frameworks can easily inspect, manage, and reuse its data.

## Why does it exist? What problem does it solve?
Provide a standardized, predictable way to build reusable software components in Java.

## How it works
- **Public no-argument constructor.** The class must have a default constructor with no parameters (`public MyBean() {}`) so frameworks can automatically create instances of it.
- **Private properties with getters and setters.** Internal variables (fields) are kept `private` for encapsulation and are accessed or modified through standard `getX()`, `setX()`, or `isX()` (for booleans) methods.
- **Implements `Serializable`.** The class implements `java.io.Serializable`, allowing the object's state to be saved to a file, written to a database, or sent over a network.

## Small example
```java
package com.example;
import java.io.Serializable;

public class User implements Serializable {
    // 1. Private properties
    private String name;
    private boolean active;

    // 2. Public no-argument constructor
    public User() {
    }

    // 3. Public getters and setters
    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public boolean isActive() {
        return active;
    }

    public void setActive(boolean active) {
        this.active = active;
    }
}
```

## Common mistakes / gotchas
- No public no-arg constructor → the page fails at request time when `useBean` tries to create the bean.
- Class left in the default package (no `package` line) → the JSP can't reference it from `class="..."`.
- Getter or setter spelled differently from the property → `getProperty`/`setProperty` can't find the property.
- No `Serializable` → usually still works, but it breaks the bean convention and matters when sessions are saved or copied.
## Source
- [[10-university/JIAT/WCD2/Day 05|Day 05]] - Lecture

## Related
- [[JSP Standard Actions]]
