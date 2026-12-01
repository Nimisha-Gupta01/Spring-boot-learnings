# 03 — Dependency Injection

> You know @Autowired works. This file explains HOW it works, the three ways to do it, and why production code uses one specific way.

---

## The three ways to inject dependencies

### 1. Field injection (what most tutorials show)

```java
@Service
public class StudentService {
    
    @Autowired
    private StudentRepository repo;
}
```

Spring directly sets the `repo` field after creating the object.

**Problems:**
- You can't write proper unit tests (you can't construct the object and pass a mock)
- The class hides what it needs — you can't tell its dependencies without reading the whole class
- Spring docs say: don't use this in production code

---

### 2. Setter injection

```java
@Service
public class StudentService {
    
    private StudentRepository repo;
    
    @Autowired
    public void setRepo(StudentRepository repo) {
        this.repo = repo;
    }
}
```

**When to use it:** For optional dependencies — if the dependency isn't available, the setter simply won't be called and the field stays null.

Rarely used in modern Spring code.

---

### 3. Constructor injection (the right way)

```java
@Service
public class StudentService {
    
    private final StudentRepository repo;
    private final EmailService emailService;
    
    // Spring sees this constructor and injects the parameters
    public StudentService(StudentRepository repo, EmailService emailService) {
        this.repo = repo;
        this.emailService = emailService;
    }
}
```

If there's only **one constructor**, `@Autowired` is optional — Spring automatically uses it.

**Why this is better:**

```
1. DEPENDENCIES ARE EXPLICIT:
   
   new StudentService(???, ???)
   
   The constructor signature tells you exactly what this class needs.
   You can't create a StudentService without providing both dependencies.

2. FIELDS CAN BE final:
   
   private final StudentRepository repo;
   
   The object is fully initialized and immutable after construction.
   No risk of a null field being used before injection happens.

3. TESTABILITY:
   
   // In tests, you pass mock objects directly:
   StudentRepository mockRepo = mock(StudentRepository.class);
   EmailService mockEmail = mock(EmailService.class);
   
   StudentService service = new StudentService(mockRepo, mockEmail);
   // No Spring needed. Clean unit test.

4. CIRCULAR DEPENDENCY DETECTION:
   
   Spring detects circular dependencies at startup with constructor injection.
   With field injection, it sometimes "works" but creates subtle bugs.
```

---

## Lombok makes constructor injection effortless

In production code you'll rarely see the constructor written manually. Lombok writes it for you.

```java
@Service
@RequiredArgsConstructor   // Lombok: generates constructor for all final fields
public class StudentService {
    
    private final StudentRepository repo;        // included in constructor
    private final EmailService emailService;      // included in constructor
    // No @Autowired needed. No constructor to write. Spring uses the generated one.
}
```

This is what you'll see in almost every production Spring class:
- `@RequiredArgsConstructor` on the class
- `private final` on each dependency
- No `@Autowired`, no manually written constructor

```
WHAT LOMBOK GENERATES BEHIND THE SCENES:

  public StudentService(StudentRepository repo, EmailService emailService) {
      this.repo = repo;
      this.emailService = emailService;
  }
  
  Spring sees this constructor, injects the beans, done.
```

---

## How Spring knows which bean to inject

### Case 1: One bean of the required type

```java
// There's only one StudentRepository bean. Spring injects it.
private final StudentRepository repo;
```

No ambiguity. Spring finds it and injects it.

---

### Case 2: Multiple beans of the same type

```java
public interface NotificationService {
    void send(String message);
}

@Service("emailNotification")
public class EmailNotificationService implements NotificationService { ... }

@Service("smsNotification")
public class SmsNotificationService implements NotificationService { ... }
```

Now Spring has two beans of type `NotificationService`. Which one to inject?

**Solution 1: `@Qualifier`**

```java
@Service
@RequiredArgsConstructor
public class AlertService {
    
    @Qualifier("emailNotification")
    private final NotificationService notificationService;
    // Spring injects EmailNotificationService specifically
}
```

**Solution 2: `@Primary`**

```java
@Service
@Primary  // use this one when no qualifier specified
public class EmailNotificationService implements NotificationService { ... }
```

---

## Reading DI in a big codebase

When you see this in a production class:

```java
@Slf4j
@Service
@RequiredArgsConstructor
public class OrderProcessingService {
    
    private final OrderRepository orderRepo;
    private final InventoryService inventoryService;
    private final PaymentService paymentService;
    private final NotificationService notificationService;
    
    @Value("${order.max.retry.count}")
    private int maxRetryCount;
    
    // ...
}
```

**What you now know:**
- `@RequiredArgsConstructor` → constructor generated by Lombok for all 4 `final` fields
- Spring injected all 4 services via that constructor
- `@Value` injects `maxRetryCount` from config (can't be in constructor — it's not a bean)
- All 4 dependencies are `final` → immutable after creation, safe to use in any method

**How to find each dependency:**
- Search for `class InventoryService` or `interface InventoryService`
- It will have `@Service` or `@Component` on it
- That's the class Spring injected here

---

## Summary

```
THREE TYPES OF INJECTION:
  Field injection:       @Autowired on the field — avoid in production
  Setter injection:      @Autowired on setter — for optional dependencies
  Constructor injection: best practice — explicit, testable, final fields

PRODUCTION PATTERN:
  @RequiredArgsConstructor + private final fields
  = Lombok writes constructor, Spring uses it

MULTIPLE BEANS OF SAME TYPE:
  @Qualifier("beanName") to pick a specific one
  @Primary to mark the default one
```

➡️ Next: [04-bean-lifecycle.md](04-bean-lifecycle.md)
