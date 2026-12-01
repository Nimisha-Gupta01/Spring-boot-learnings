# Module 02 — Layers: Controller / Service / Repository / Entity

> This module answers: "What goes where, and why?" — the most important structural concept for reading and writing production Spring code.

---

## Why layers exist

A big codebase without layers is a pile of code where any class can call any other class. That means:
- One change breaks five unrelated things
- You can't test business logic without a database
- You can't understand what a class does without reading its entire call tree

Layers draw clear boundaries. Each layer has one job and talks only to the layer next to it.

---

## The four layers (and what each does)

```
HTTP Request
     ↓
┌─────────────────────────────────────────────┐
│  CONTROLLER (@RestController)                │
│  Job: handle HTTP. Parse input, call service,│
│       return response. NOTHING ELSE.         │
└────────────────────┬────────────────────────┘
                     ↓
┌─────────────────────────────────────────────┐
│  SERVICE (@Service)                          │
│  Job: business logic. The rules of your app. │
│       Calls repositories. Coordinates work.  │
└────────────────────┬────────────────────────┘
                     ↓
┌─────────────────────────────────────────────┐
│  REPOSITORY (@Repository / JpaRepository)    │
│  Job: database access. Reads and writes.     │
│       No business logic here.                │
└────────────────────┬────────────────────────┘
                     ↓
┌─────────────────────────────────────────────┐
│  ENTITY (@Entity)                            │
│  Job: represent a database row as a Java     │
│       object. Maps columns to fields.        │
└─────────────────────────────────────────────┘
```

---

## Files in this module

| File | What you'll learn |
|------|-------------------|
| [01-controller.md](01-controller.md) | What controllers do, what they DON'T do, DTOs |
| [02-service.md](02-service.md) | Business logic layer, transactions, coordination |
| [03-repository.md](03-repository.md) | JpaRepository, query methods, custom queries |
| [04-entity.md](04-entity.md) | Mapping Java classes to database tables |
| [05-write-it-yourself.md](05-write-it-yourself.md) | Build all 4 layers for your Student API |

---

## The mental model

When you read a big codebase:
1. Find the **Controller** → that's the entry point for a feature
2. It calls a **Service** → that's where the logic is
3. The Service calls a **Repository** → that's where data comes from
4. The Repository works with **Entities** → those are the database tables

One feature → four files, each with one responsibility.

---

## Core mental model for the module

```
RULE: each layer knows about the layer BELOW it, never ABOVE it.

  Controller → knows about Service
  Service    → knows about Repository
  Repository → knows about Entity

  Service does NOT call Controller.
  Repository does NOT call Service.
  
  When you see a service calling another service: fine.
  When you see a controller accessing a repository directly: wrong.
```

➡️ Start: [01-controller.md](01-controller.md)
