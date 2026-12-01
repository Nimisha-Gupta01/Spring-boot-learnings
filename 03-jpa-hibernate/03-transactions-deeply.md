# 03 — Transactions Deeply

> You know @Transactional starts a transaction. This file covers what happens when transactions call each other, what gets rolled back and when, and the common gotchas.

---

## Transaction propagation

**Propagation** = what happens when a `@Transactional` method calls another `@Transactional` method.

The default is `REQUIRED`:

```java
@Service
@RequiredArgsConstructor
public class EnrollmentService {
    
    private final StudentService studentService;
    private final CourseService courseService;
    
    @Transactional  // propagation = REQUIRED (default)
    public void enroll(Long studentId, Long courseId) {
        studentService.addCourse(studentId, courseId);  // ← also @Transactional
        courseService.decrementSeats(courseId);          // ← also @Transactional
    }
}
```

```
PROPAGATION = REQUIRED (default):

  enroll() starts transaction T1
     ↓
  studentService.addCourse() — REQUIRED: joins existing T1
     ↓
  courseService.decrementSeats() — REQUIRED: joins existing T1
     ↓
  enroll() commits T1 → both changes committed together
  
  If addCourse() throws → T1 rolled back → decrementSeats() changes also gone
```

This is the right behavior: all three methods participate in one transaction. If anything fails, nothing is committed.

---

## Propagation types you'll see in production

```
REQUIRED (default):
  Join existing transaction if one exists.
  Start a new one if there isn't one.
  → Most common. Use for all standard service methods.

REQUIRES_NEW:
  Always start a NEW transaction.
  Suspend the current one (if any) while this method runs.
  
  Use case: logging an audit event that must be committed even
  if the main transaction rolls back.

  @Transactional(propagation = Propagation.REQUIRES_NEW)
  public void logAuditEvent(String event) {
      // This always commits, even if the caller rolls back.
  }

SUPPORTS:
  Join existing transaction if one exists.
  Run without transaction if there isn't one.
  → For read-only methods that work in both transactional and non-transactional contexts.

NOT_SUPPORTED:
  Suspend current transaction and run without one.
  → Rare. For methods that must not run in a transaction.

MANDATORY:
  Must be called within an existing transaction.
  Throws if no transaction exists.
  → For internal methods that should never be called without a transaction.

NEVER:
  Must NOT be called within a transaction.
  Throws if a transaction exists.
```

---

## Rollback rules

By default, `@Transactional` rolls back on **unchecked exceptions** (RuntimeException and its subclasses).

It does **NOT** roll back on checked exceptions.

```java
@Transactional
public void processPayment(Long orderId) throws PaymentException {
    
    orderRepo.updateStatus(orderId, "PROCESSING");
    
    paymentGateway.charge(order.getAmount());  // throws PaymentException (checked)
    // ← If this throws: THE TRANSACTION IS NOT ROLLED BACK
    // orderRepo.updateStatus already ran, and it stays committed.
    
    orderRepo.updateStatus(orderId, "PAID");
}
```

**Why?** The idea was that checked exceptions are "expected" scenarios (like a payment being declined), not programming errors, so the developer might want to handle them differently.

**In practice, this causes bugs.** Here's how to fix it:

```java
// Option 1: explicitly include checked exceptions in rollback
@Transactional(rollbackFor = PaymentException.class)
public void processPayment(Long orderId) throws PaymentException {
    // Now PaymentException causes rollback
}

// Option 2: change PaymentException to extend RuntimeException
// Then it rolls back by default.
// Most production code does this — checked exceptions are rare in Spring.

// Option 3: catch and re-throw as RuntimeException
@Transactional
public void processPayment(Long orderId) {
    try {
        // ...
        paymentGateway.charge(amount);
    } catch (PaymentException e) {
        throw new PaymentProcessingException("Payment failed", e);
        // PaymentProcessingException extends RuntimeException → rolls back
    }
}
```

---

## The `readOnly = true` optimization

```java
@Transactional(readOnly = true)
public List<StudentResponse> findAll() {
    return studentRepo.findAll()
                      .stream()
                      .map(this::toResponse)
                      .collect(Collectors.toList());
}
```

What `readOnly = true` does:
1. **Performance**: Hibernate skips dirty checking (no need to track changes)
2. **Signal**: documents intent — this method doesn't write
3. **Database optimization**: some databases use read replicas for readOnly transactions

A common production pattern — put `readOnly = true` on the whole class, then override with write `@Transactional` on specific methods:

```java
@Service
@Transactional(readOnly = true)   // class default: all reads
@RequiredArgsConstructor
public class StudentService {
    
    public List<StudentResponse> findAll() { ... }  // readOnly
    public StudentResponse findById(Long id) { ... } // readOnly
    
    @Transactional  // overrides class default: this one writes
    public StudentResponse create(CreateStudentRequest request) { ... }
    
    @Transactional  // overrides: this one writes
    public void delete(Long id) { ... }
}
```

---

## The self-invocation problem

This is a subtle but common gotcha in Spring.

```java
@Service
public class NotificationService {
    
    @Transactional
    public void sendBatch(List<String> emails) {
        for (String email : emails) {
            sendOne(email);  // ← this calls another method in the SAME class
        }
    }
    
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void sendOne(String email) {
        // Expected: each sendOne() runs in its own new transaction.
        // Actual: @Transactional is IGNORED here.
        // Why? Spring proxies don't intercept self-invocation.
    }
}
```

**Why this happens:** Spring's `@Transactional` works via a proxy class. When you call `this.sendOne()`, you're calling the method directly on the real object — the proxy is bypassed.

**Fixes:**

```java
// Fix 1: inject the service into itself (looks weird but works)
@Service
@RequiredArgsConstructor
public class NotificationService {
    
    private final NotificationService self;  // inject the proxy version of itself
    
    @Transactional
    public void sendBatch(List<String> emails) {
        for (String email : emails) {
            self.sendOne(email);  // calls the PROXY → @Transactional works
        }
    }
    
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void sendOne(String email) { ... }
}

// Fix 2: move sendOne() to a separate service
@Service
public class SingleNotificationService {
    
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void sendOne(String email) { ... }
}

@Service
@RequiredArgsConstructor
public class NotificationService {
    
    private final SingleNotificationService singleService;
    
    @Transactional
    public void sendBatch(List<String> emails) {
        for (String email : emails) {
            singleService.sendOne(email);  // different bean = proxy works
        }
    }
}
```

Fix 2 is the cleaner design and preferred in production.

---

## Reading transaction annotations in production code

```java
@Slf4j
@Service
@Transactional(readOnly = true)
@RequiredArgsConstructor
public class SupplierRiskService {
    
    private final SupplierRepository supplierRepo;
    private final AuditService auditService;
    
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void recalculateRisk(String supplierId) {
        
        // Runs in its own transaction.
        // If something fails here, only THIS rollback happens.
        // Audit log in the caller is unaffected.
        
        Supplier supplier = supplierRepo.findById(supplierId).orElseThrow();
        double score = calculateRisk(supplier);
        supplier.setRiskScore(score);
    }
    
    @Transactional
    public void processRiskBatch(List<String> supplierIds) {
        for (String id : supplierIds) {
            try {
                recalculateRisk(id);  // each runs in its own transaction
            } catch (Exception e) {
                log.error("Risk calculation failed for supplier {}: {}", id, e.getMessage());
                auditService.logFailure(id, e.getMessage());
                // Failure on one supplier doesn't stop the whole batch
            }
        }
    }
}
```

**What you can read:**
- `@Transactional(readOnly = true)` on class → default for all methods
- `@Transactional(propagation = REQUIRES_NEW)` on `recalculateRisk` → always a new transaction
- `@Transactional` on `processRiskBatch` → joins existing or creates new (overrides readOnly)
- The try/catch in the loop: each supplier's failure is isolated, batch continues

---

## Summary

```
PROPAGATION (what happens when @Transactional calls @Transactional):
  REQUIRED (default): join existing transaction
  REQUIRES_NEW: always start a new transaction (suspends existing)
  SUPPORTS: join if exists, no transaction if not
  MANDATORY: must be in a transaction (throws if not)

ROLLBACK:
  Default: rollback on RuntimeException (unchecked)
  NOT rolled back on: checked exceptions
  Fix: rollbackFor = SomeCheckedException.class
  Best practice: use RuntimeException subclasses for custom exceptions

READONLY:
  @Transactional(readOnly = true)
  Skips dirty checking, signals read-only intent, enables DB optimizations
  Use: class-level default, override for write methods

SELF-INVOCATION:
  @Transactional is ignored when a method calls another method on the SAME object
  Fix: separate the method into a different Spring bean
```

➡️ Next: [04-write-it-yourself.md](04-write-it-yourself.md)
