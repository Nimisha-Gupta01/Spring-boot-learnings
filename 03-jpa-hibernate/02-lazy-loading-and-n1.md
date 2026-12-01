# 02 — Lazy Loading and the N+1 Problem

> Two of the most common sources of production bugs and performance problems. Understanding these will help you avoid them and recognize them in existing code.

---

## LazyInitializationException

This is one of the most common Spring/JPA errors in production. Here's why it happens.

```java
@Entity
public class Student {
    
    @ManyToOne(fetch = FetchType.LAZY)  // LAZY = don't load until accessed
    @JoinColumn(name = "department_id")
    private Department department;
}
```

```java
// In the service:
public StudentResponse findById(Long id) {
    Student student = studentRepo.findById(id).orElseThrow();
    // SQL ran: SELECT * FROM students WHERE id = ?
    // student.department is a PROXY — not loaded yet
    
    return toResponse(student);  // doesn't access department. Fine.
}
```

That works. But this crashes:

```java
public StudentWithDepartmentResponse findById(Long id) {
    Student student = studentRepo.findById(id).orElseThrow();
    // SQL ran: SELECT * FROM students WHERE id = ?
    // The findById transaction ends here — Hibernate session closes
    
    // Now we're OUTSIDE the transaction:
    String deptName = student.getDepartment().getName();
    // ← CRASH: LazyInitializationException
    // The department proxy tries to load from DB,
    // but the Hibernate session is closed.
}
```

---

## Three fixes for LazyInitializationException

### Fix 1: Access within the transaction (most common)

```java
@Transactional  // keep the session open while we access the lazy field
public StudentWithDepartmentResponse findById(Long id) {
    Student student = studentRepo.findById(id).orElseThrow();
    // Department not loaded yet
    
    String deptName = student.getDepartment().getName();
    // ← Session is still open (we're inside @Transactional)
    // SQL: SELECT * FROM departments WHERE id = ?
    // Now works.
    
    return toResponse(student, deptName);
}
```

### Fix 2: Fetch with JOIN in the query

```java
// In the repository:
@Query("SELECT s FROM Student s LEFT JOIN FETCH s.department WHERE s.id = :id")
Optional<Student> findByIdWithDepartment(@Param("id") Long id);

// Now student.department is fully loaded — no lazy proxy.
// No transaction extension needed.
```

### Fix 3: Use a DTO projection (best for read-heavy endpoints)

```java
// Return a DTO that only contains what you need:
@Query("SELECT new com.example.studentapi.dto.StudentSummary(" +
       "s.id, s.name, s.email, s.department.name) " +
       "FROM Student s LEFT JOIN s.department " +
       "WHERE s.id = :id")
Optional<StudentSummary> findSummaryById(@Param("id") Long id);
```

This never loads the full entities — just the fields you asked for.

---

## The N+1 Problem

The N+1 problem is a performance issue that's very common in JPA code. It's when you accidentally run hundreds of SQL queries instead of one.

**The setup:**

```java
@Entity
public class Department {
    
    @OneToMany(mappedBy = "department", fetch = FetchType.LAZY)
    private List<Student> students;
}
```

**The problem:**

```java
// Find all departments, then print each department with its student count:
@Transactional
public void printDepartmentStats() {
    List<Department> departments = departmentRepo.findAll();
    // SQL 1: SELECT * FROM departments
    // Returns 50 departments
    
    for (Department dept : departments) {
        int count = dept.getStudents().size();
        // SQL 2:  SELECT * FROM students WHERE department_id = 1
        // SQL 3:  SELECT * FROM students WHERE department_id = 2
        // SQL 4:  SELECT * FROM students WHERE department_id = 3
        // ...
        // SQL 51: SELECT * FROM students WHERE department_id = 50
        
        System.out.println(dept.getName() + ": " + count + " students");
    }
}
// Total: 1 + 50 = 51 queries for what could be 1 or 2 queries.
```

This is "N+1": 1 query to load the list, then N more queries (one per item) to load the related data.

**In production with 1000 departments: 1001 queries. The app slows to a crawl.**

---

## Fixing N+1

### Fix 1: JOIN FETCH (fetch everything in one query)

```java
// In repository:
@Query("SELECT d FROM Department d LEFT JOIN FETCH d.students")
List<Department> findAllWithStudents();

// One SQL: SELECT d.*, s.* FROM departments d LEFT JOIN students s ON s.department_id = d.id
// Loads all departments AND all their students in one round trip.
```

### Fix 2: Use a DTO with aggregation

```java
// If you just need the count, don't load the students at all:
@Query("SELECT new com.example.dto.DepartmentStats(d.name, COUNT(s)) " +
       "FROM Department d LEFT JOIN d.students s " +
       "GROUP BY d.id, d.name")
List<DepartmentStats> findDepartmentStats();

// One SQL: SELECT d.name, COUNT(s.id) FROM departments d LEFT JOIN students s GROUP BY d.id
// No N+1. Exactly the data you need.
```

### Fix 3: `@EntityGraph` (for specific use cases)

```java
@EntityGraph(attributePaths = {"students"})
@Query("SELECT d FROM Department d")
List<Department> findAllWithStudentsGraph();

// Same result as JOIN FETCH, different syntax.
// @EntityGraph is useful when you want conditional eager loading.
```

---

## How to detect N+1 in production

Add this to `application.properties`:

```properties
# Log all SQL queries
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true

# Log query statistics (shows how many queries ran)
logging.level.org.hibernate.stat=DEBUG
spring.jpa.properties.hibernate.generate_statistics=true
```

Then watch the logs. If you see the same query repeated with different IDs, you have an N+1 problem.

---

## Reading lazy loading in production code

When you see code like this:

```java
@Transactional(readOnly = true)
public List<StudentSummaryDto> findStudentsByDepartment(Long deptId) {
    return studentRepo.findByDepartmentId(deptId)
                      .stream()
                      .map(s -> new StudentSummaryDto(
                          s.getId(),
                          s.getName(),
                          s.getDepartment().getName()  // ← accesses lazy field
                      ))
                      .collect(Collectors.toList());
}
```

**Question to ask:** is `department` lazy? If yes, is this in a `@Transactional` method?

- Yes `@Transactional` → will work, but N+1 risk (one query per student to load their department)
- No `@Transactional` → LazyInitializationException

**Better version** avoids both problems:

```java
@Query("SELECT s FROM Student s LEFT JOIN FETCH s.department WHERE s.department.id = :deptId")
List<Student> findByDepartmentIdWithDept(@Param("deptId") Long deptId);
```

One query. No lazy access outside transaction. No N+1.

---

## Summary

```
LazyInitializationException:
  Cause: accessing a lazy field after the Hibernate session closed
  Fixes:
    1. Add @Transactional to the calling method
    2. Use JOIN FETCH in the repository query
    3. Use DTO projection (best for read endpoints)

N+1 Problem:
  Cause: loading a list, then accessing a lazy field on each item
  → 1 query for the list + N queries for the lazy data = N+1 queries
  Fixes:
    1. JOIN FETCH in the query (loads everything at once)
    2. DTO projection with aggregation (don't load entities at all)
    3. @EntityGraph for conditional eager loading
  Detection: enable spring.jpa.show-sql=true and count repeated queries

RULE OF THUMB:
  If you need related data, fetch it in the query.
  Don't rely on lazy loading inside a loop.
```

➡️ Next: [03-transactions-deeply.md](03-transactions-deeply.md)
