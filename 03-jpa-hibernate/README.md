# Module 03 — JPA & Hibernate Deeply

> Module 02 showed you the layers. This module explains what happens behind the scenes when Spring talks to the database — and why that matters when reading production code.

---

## Why this module matters

You'll see production code like:

```java
@Transactional
public void updateName(Long id, String newName) {
    Student student = studentRepo.findById(id).orElseThrow();
    student.setName(newName);
    // No save() call here. How does this work?
}
```

Or:

```java
// This works fine most of the time:
student.getCourses().size();

// This crashes with LazyInitializationException sometimes:
student.getCourses().size();
```

Both of these make no sense until you understand the Persistence Context — the central concept of JPA.

---

## Files in this module

| File | What you'll learn |
|------|-------------------|
| [01-persistence-context.md](01-persistence-context.md) | The session that tracks your entities; why save() is optional |
| [02-lazy-loading-and-n1.md](02-lazy-loading-and-n1.md) | Lazy loading, LazyInitializationException, N+1 query problem |
| [03-transactions-deeply.md](03-transactions-deeply.md) | Propagation, isolation, rollback rules — what @Transactional really does |
| [04-write-it-yourself.md](04-write-it-yourself.md) | Exercises using all three concepts in your student-api |

---

## Core mental model

```
JPA (Jakarta Persistence API):
  A specification — a set of rules for how Java objects should map
  to databases. JPA defines the annotations (@Entity, @Id, etc.)
  and the API (EntityManager, etc.).

Hibernate:
  The most popular implementation of JPA.
  When you use Spring Data JPA, Hibernate is what's actually running.
  You rarely interact with Hibernate directly — Spring and JPA
  annotations sit on top.

Spring Data JPA:
  Spring's layer on top of JPA/Hibernate.
  Gives you JpaRepository, query methods, automatic transactions.
  
  YOU WRITE:  @Entity + JpaRepository methods
  SPRING:     generates queries
  HIBERNATE:  executes them against the database
  DATABASE:   stores the data
```

➡️ Start: [01-persistence-context.md](01-persistence-context.md)
