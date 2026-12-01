# Spring Boot Learnings

Learning Spring Boot at production level — the kind of code you'd read and write at SAP or any large enterprise.

## How this repo works

Each module has:
- **Theory** — the *why*, not just the what. Explains what Spring is actually doing behind the scenes.
- **Code to write yourself** — not copy-paste. Read the explanation, then write the code from scratch.
- **Reading exercises** — real patterns from production codebases, with annotations explained line by line.
- **Common mistakes** — what goes wrong and why.

## Modules

| # | Module | What you learn |
|---|--------|----------------|
| 01 | [How Spring Works](01-how-spring-works/) | IoC container, beans, `@Autowired`, why annotations work |
| 02 | [Layers — Controller / Service / Repository](02-layers/) | How a real API is structured, what goes where and why |
| 03 | [JPA & Hibernate Deeply](03-jpa-hibernate/) | Entities, relationships, lazy loading, N+1 problem, transactions |
| 04 | [Configuration at Scale](04-configuration/) | `application.yml`, profiles, externalized config, secrets |
| 05 | [Exception Handling & Validation](05-exception-handling/) | Production-grade error handling, `@Valid`, custom exceptions |
| 06 | [Reading Big Codebases](06-reading-code/) | How to navigate unfamiliar Spring code, trace a request end-to-end |

## The project you'll build

Throughout these modules you'll build a **Student Management API** — simple domain, real production patterns. By the end you'll have a working Spring Boot application with proper layering, database integration, validation, error handling, and configuration.

Each module adds to it step by step.

## Prerequisites

- Java basics (OOP, classes, collections, generics)
- Basic Spring Boot (know what `@SpringBootApplication` and `@RestController` are)
- Maven or Gradle (knowing one is enough)
