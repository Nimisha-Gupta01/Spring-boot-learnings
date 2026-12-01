# 01 — IoC and Beans

> This is the most important concept in all of Spring. Everything else builds on this.

---

## The problem Spring solves

In any real application, you have many objects that depend on each other.

```
Example: A Student API

  StudentController needs StudentService
  StudentService needs StudentRepository
  StudentRepository needs a database connection (DataSource)
  StudentService also needs EmailService
  EmailService needs SMTP configuration
```

Without Spring, you create and connect these manually. In a small app that's fine. In an SAP-scale app with hundreds of services, it becomes unmanageable:

```java
// Without Spring — you manage everything

public class Main {
    public static void main(String[] args) {
        
        // Create the database connection
        DataSource dataSource = new HikariDataSource(dbConfig);
        
        // Create the repository, give it the connection
        StudentRepository repo = new StudentRepository(dataSource);
        
        // Create email config
        SmtpConfig smtpConfig = new SmtpConfig("smtp.gmail.com", 587);
        
        // Create email service, give it the config
        EmailService emailService = new EmailService(smtpConfig);
        
        // Create the service, give it both dependencies
        StudentService service = new StudentService(repo, emailService);
        
        // Create the controller, give it the service
        StudentController controller = new StudentController(service);
        
        // Now you can use controller.
        // Imagine doing this for 200 classes. Nightmare.
    }
}
```

---

## What Spring does instead

Spring **reads your classes**, sees what they need, creates them, and **wires them together automatically**.

You just tell Spring:
- "This class is a component, manage it" → `@Component`
- "This class needs that class" → `@Autowired`

Spring does the rest.

```java
// With Spring — Spring manages everything

@Component
public class StudentRepository {
    // Spring creates this, gives it the DataSource automatically
}

@Service  // same as @Component, but signals "this is business logic"
public class StudentService {
    
    @Autowired
    private StudentRepository repo;  // Spring injects this
    
    @Autowired
    private EmailService emailService;  // Spring injects this
}

@RestController  // same as @Component, but signals "this handles HTTP"
public class StudentController {
    
    @Autowired
    private StudentService service;  // Spring injects this
}
```

When your app starts, Spring:
1. Scans your code for all classes with `@Component` (and its variants)
2. Creates an instance of each one
3. Looks at what each one needs (`@Autowired`)
4. Injects those dependencies

---

## What is a "Bean"?

**A bean is any object that Spring creates and manages.**

That's it. If Spring created it, it's a bean. If you created it with `new`, it's not a bean.

```java
// This is a bean — Spring created it
@Component
public class EmailService { ... }

// This is NOT a bean — you created it with new
EmailService emailService = new EmailService();
```

Why does this matter?

- Only beans can be `@Autowired` into other beans
- Only beans have their lifecycle managed by Spring
- Only beans get features like transactions, caching, security

```
SPRING'S CONTAINER:

  ┌─────────────────────────────────────────────┐
  │            Spring IoC Container              │
  │                                              │
  │   bean: StudentController                   │
  │   bean: StudentService                      │
  │   bean: StudentRepository                   │
  │   bean: EmailService                        │
  │   bean: DataSource                          │
  │                                              │
  │   All wired together. All managed.          │
  └─────────────────────────────────────────────┘
  
  Spring holds all beans.
  When one bean needs another, Spring provides it.
  You never call new on managed objects.
```

---

## Bean scope: how many instances?

By default, Spring creates **one instance** of each bean for the entire application. This is called **Singleton scope**.

```java
// Spring creates ONE StudentService object.
// Every class that @Autowires StudentService gets THE SAME object.

@Service
public class StudentService { ... }
```

This is fine for stateless services (which is what most services should be).

```
SINGLETON SCOPE (default):

  Spring container:
    StudentService → [one instance, shared by everyone]
  
  StudentController.service → same object
  AdminController.service   → same object
  ReportController.service  → same object


PROTOTYPE SCOPE (create new for each injection):

  @Scope("prototype")
  @Component
  public class ReportBuilder { ... }
  
  Spring creates a NEW ReportBuilder every time one is requested.
  Use this rarely — only for objects that hold state between uses.
```

---

## How Spring finds your beans: Component Scanning

Spring doesn't scan every Java class on your machine. It scans a specific package — defined by where your `@SpringBootApplication` class is.

```java
// Your main class
package com.example.studentapi;

@SpringBootApplication
public class StudentApiApplication {
    public static void main(String[] args) {
        SpringApplication.run(StudentApiApplication.class, args);
    }
}
```

Spring scans `com.example.studentapi` and **all subpackages**:
- `com.example.studentapi.controller` ✓
- `com.example.studentapi.service` ✓
- `com.example.studentapi.repository` ✓
- `com.example.otherstuff` ✗ (different root package — NOT scanned)

```
PACKAGE STRUCTURE (follow this always):

  com.example.studentapi
  ├── StudentApiApplication.java      ← main class here
  ├── controller/
  │   └── StudentController.java
  ├── service/
  │   └── StudentService.java
  ├── repository/
  │   └── StudentRepository.java
  └── model/
      └── Student.java
  
  Everything is under the same root package.
  Spring scans all of it automatically.
```

---

## Why this matters in a big codebase

When you open a large Spring project at SAP:

```java
@Service
@Transactional
@Slf4j
public class SupplierRiskService {

    @Autowired
    private SupplierRepository supplierRepo;
    
    @Autowired
    private RiskCalculationEngine riskEngine;
    
    @Autowired
    private NotificationService notificationService;
    
    // ...
}
```

You now know:
- `@Service` → this is a bean, Spring manages it
- `@Autowired` fields → Spring injected these, no `new` anywhere
- `supplierRepo`, `riskEngine`, `notificationService` are all beans too
- They're all in Spring's container, wired together

You can find `SupplierRepository` by searching for `@Repository` or `interface SupplierRepository`. You can find `RiskCalculationEngine` by searching for `@Component` or `@Service`. You don't need to trace where these objects were created — Spring created them all.

---

## Common mistakes

```
MISTAKE 1: Using new on a Spring-managed class

  // WRONG — this creates a plain object, not a Spring bean
  StudentService service = new StudentService();
  
  // The StudentService you created with new won't have its
  // @Autowired fields injected. They'll be null.
  // This causes NullPointerException at runtime.

  // RIGHT — let Spring inject it
  @Autowired
  private StudentService service;


MISTAKE 2: @Autowired field is null

  Symptom: NullPointerException when calling service.doSomething()
  Cause: Either:
    (a) The class using @Autowired is not itself a bean
        (you created it with new, not Spring)
    (b) The class being @Autowired is not a bean
        (missing @Component/@Service/@Repository)
    (c) It's in the wrong package (outside component scan)
  
  Debug: check all three before anything else.


MISTAKE 3: Circular dependency

  @Service
  public class ServiceA {
      @Autowired ServiceB b;  // A needs B
  }
  
  @Service
  public class ServiceB {
      @Autowired ServiceA a;  // B needs A
  }
  
  Spring can't create either one without the other.
  Error: "The dependencies of some of the beans form a cycle"
  
  Fix: redesign so one doesn't depend on the other,
       or extract the shared logic into a third bean.
```

---

## Summary

```
IoC (Inversion of Control):
  Spring manages object creation and wiring.
  You declare what you need, Spring provides it.

Bean:
  Any object Spring creates and manages.
  Created via @Component, @Service, @Repository, @RestController.

@Autowired:
  Tells Spring: "inject a bean of this type here."
  Only works inside beans (Spring-managed objects).

Component Scanning:
  Spring scans the package of your @SpringBootApplication class
  and all subpackages for beans.

Singleton scope:
  One instance per bean, shared across the application.
  Default and usually what you want for stateless services.
```

➡️ Next: [02-annotations-explained.md](02-annotations-explained.md)
