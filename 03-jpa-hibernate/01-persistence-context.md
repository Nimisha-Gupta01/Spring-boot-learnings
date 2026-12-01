# 01 — The Persistence Context

> The persistence context is the reason why some JPA code "just works" in ways that seem like magic. Once you understand it, production code becomes predictable.

---

## What is the Persistence Context?

The Persistence Context is a **session** between your application and the database. During that session, Hibernate tracks all the entities you've loaded.

```
TRANSACTION STARTS
  ↓
Persistence Context opens (Hibernate starts tracking)
  ↓
You load some entities (findById, findAll, etc.)
  ↓
Persistence Context holds references to those entities
  ↓
You change those entities (setName, setEmail, etc.)
  ↓
Persistence Context detects the changes ("dirty checking")
  ↓
TRANSACTION COMMITS
  ↓
Hibernate automatically runs UPDATE queries for changed entities
  ↓
Persistence Context closes
```

This is why `save()` is sometimes not needed — Hibernate sees the change and flushes it at commit time.

---

## Three states of an entity

```
TRANSIENT:
  Created with new, not yet tracked by Hibernate.
  
  Student student = new Student();  // transient
  student.setName("Nimisha");        // transient — Hibernate doesn't know about this
  
  studentRepo.save(student);         // NOW it enters the persistence context


MANAGED (Persistent):
  Loaded from the database, tracked by the persistence context.
  Any change you make is detected automatically.
  
  @Transactional
  public void updateName(Long id, String name) {
      Student student = studentRepo.findById(id).orElseThrow();
      // ← student is now MANAGED by Hibernate
      
      student.setName(name);
      // ← change detected ("dirty")
      
      // No save() needed. At commit, Hibernate will run:
      // UPDATE students SET name = ? WHERE id = ?
  }


DETACHED:
  Was managed, but the transaction ended (persistence context closed).
  Hibernate is no longer tracking it.
  
  Student student = studentService.findById(1L);
  // ← This returned a StudentResponse DTO, not an entity.
  // But if it returned an entity, once outside the transaction, it would be detached.
  
  // Accessing lazy fields on a detached entity → LazyInitializationException
```

---

## Dirty checking in action

```java
@Service
@RequiredArgsConstructor
public class StudentService {
    
    private final StudentRepository studentRepo;
    
    // VERSION A — with explicit save()
    @Transactional
    public void updateEmail_explicit(Long id, String newEmail) {
        Student student = studentRepo.findById(id).orElseThrow();
        student.setEmail(newEmail);
        studentRepo.save(student);  // explicit save — also valid, same result
    }
    
    // VERSION B — without explicit save()
    @Transactional
    public void updateEmail_implicit(Long id, String newEmail) {
        Student student = studentRepo.findById(id).orElseThrow();
        student.setEmail(newEmail);
        // No save(). At commit, Hibernate runs: UPDATE students SET email = ? WHERE id = ?
    }
    
    // Both produce identical SQL. Version B is more idiomatic JPA.
    // Version A is clearer for beginners and also totally fine.
}
```

```
WHICH ONE TO USE?

  Production codebases vary. You'll see both.
  
  Explicit save() is clearer (less "magic").
  Implicit save() is more idiomatic JPA.
  
  Consistency matters most: pick one style per codebase.
  When you read code, know that an absent save() doesn't mean the entity
  isn't being saved — the transaction will flush it.
```

---

## First-level cache

The persistence context also acts as a **cache within a transaction**.

```java
@Transactional
public void processStudent(Long id) {
    Student first = studentRepo.findById(id).orElseThrow();
    // SQL: SELECT * FROM students WHERE id = ?
    
    // ... some other code ...
    
    Student second = studentRepo.findById(id).orElseThrow();
    // NO SQL — returns the SAME Java object from the persistence context
    
    System.out.println(first == second);  // true — same object reference
}
```

Calling `findById` twice with the same id in the same transaction does **not** hit the database twice. Hibernate returns the cached entity from the persistence context.

This is automatic and you don't need to manage it. But it explains why:
1. Within a transaction, two reads of the same entity are consistent
2. If another thread changes the database between your two reads, you won't see it (until a new transaction)

---

## `save()` returns the managed entity

There's one subtle thing about `save()`:

```java
@Transactional
public StudentResponse create(CreateStudentRequest request) {
    Student student = new Student();  // transient
    student.setName(request.getName());
    student.setEmail(request.getEmail());
    
    Student saved = studentRepo.save(student);
    // ← saved is DIFFERENT from student for new entities
    // The database generated the id. saved.getId() has it.
    // student.getId() might still be null.
    
    return toResponse(saved);  // use saved, not student
}
```

For **new entities** (INSERT): `save()` returns the entity with the generated id. Always use the returned value.

For **existing entities** (UPDATE): `save()` returns the same managed entity. Usually the same as your input.

---

## Reading production code with this knowledge

```java
@Slf4j
@Service
@Transactional(readOnly = true)
@RequiredArgsConstructor
public class SupplierService {
    
    private final SupplierRepository supplierRepo;
    
    @Transactional  // read-write
    public void processRiskUpdate(String supplierId, double newScore) {
        
        // 1. Load entity — now MANAGED in the persistence context
        Supplier supplier = supplierRepo.findById(supplierId).orElseThrow();
        
        // 2. Update — dirty checking detects this
        supplier.setRiskScore(newScore);
        supplier.setLastEvaluatedAt(Instant.now());
        
        // 3. No save() — at commit, Hibernate will:
        //    UPDATE suppliers SET risk_score = ?, last_evaluated_at = ? WHERE id = ?
        
        log.info("Updated risk score for {}: {}", supplierId, newScore);
    }
    
    public List<Supplier> findHighRisk(double threshold) {
        // readOnly transaction — no dirty checking, slightly faster
        return supplierRepo.findByRiskScoreGreaterThan(threshold);
    }
}
```

**You can now read this and understand why no `save()` is needed** — the entity is managed, dirty checking handles it at commit.

---

## Summary

```
PERSISTENCE CONTEXT:
  A session between your app and the database.
  Tracks entities you've loaded (MANAGED state).
  Detects changes (dirty checking).
  Flushes changes to the database at transaction commit.

THREE ENTITY STATES:
  TRANSIENT  → new entity, not tracked (created with new)
  MANAGED    → loaded from DB within a transaction, tracked
  DETACHED   → was managed, transaction ended, no longer tracked

DIRTY CHECKING:
  Changes to MANAGED entities are automatically persisted at commit.
  save() is optional for managed entities (but explicit is also fine).

FIRST-LEVEL CACHE:
  Same entity loaded twice in one transaction = one SQL query.
  Second load returns the cached Java object.

save() RULE:
  For new entities: always use the return value (it has the generated id).
  For managed entities: optional.
```

➡️ Next: [02-lazy-loading-and-n1.md](02-lazy-loading-and-n1.md)
