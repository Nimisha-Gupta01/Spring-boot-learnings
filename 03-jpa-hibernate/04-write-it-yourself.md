# 04 — Write It Yourself

> Practice the three JPA concepts from this module in your student-api project.

---

## Exercise 1: Observe dirty checking

**Goal:** See dirty checking in action — update an entity without calling save().

**Instructions:**

1. Add an `updateName` method to `StudentService`:
   ```java
   @Transactional
   public StudentResponse updateName(Long id, String newName) {
       // Load the student
       // Set the new name — but DON'T call studentRepo.save()
       // Return the response
   }
   ```

2. Add a `PUT /api/students/{id}/name` endpoint to your controller that calls this.

3. Test it:
   ```bash
   # Create a student
   curl -X POST http://localhost:8080/api/students \
     -H "Content-Type: application/json" \
     -d '{"name": "Nimisha", "email": "n@example.com", "age": 22}'
   
   # Update the name (no save() in the service)
   curl -X PUT "http://localhost:8080/api/students/1/name?newName=Nimisha+Gupta"
   
   # Verify the name was changed
   curl http://localhost:8080/api/students/1
   ```

4. Enable SQL logging and observe the UPDATE query in the logs:
   ```properties
   # application.properties
   spring.jpa.show-sql=true
   spring.jpa.properties.hibernate.format_sql=true
   ```

**Expected log output:**
```
Hibernate: update students set email=?,name=?,age=? where id=?
```

<details>
<summary>Solution (try first)</summary>

```java
// In StudentService:
@Transactional
public StudentResponse updateName(Long id, String newName) {
    Student student = studentRepo.findById(id)
        .orElseThrow(() -> new RuntimeException("Student not found: " + id));
    student.setName(newName);
    // No save() — dirty checking handles it at commit
    return toResponse(student);
}
```

```java
// In StudentController:
@PutMapping("/{id}/name")
public StudentResponse updateName(
        @PathVariable Long id,
        @RequestParam String newName) {
    return studentService.updateName(id, newName);
}
```

</details>

---

## Exercise 2: Trigger and fix LazyInitializationException

**Goal:** understand why the exception happens, then fix it properly.

**Setup:** Add a `Department` entity and a relationship to `Student`.

1. Create `Department.java` in the `entity` package:
   ```java
   @Entity
   @Table(name = "departments")
   @Getter @Setter @NoArgsConstructor
   public class Department {
       @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
       private Long id;
       
       @Column(nullable = false)
       private String name;
   }
   ```

2. Add a lazy relationship to `Student`:
   ```java
   @ManyToOne(fetch = FetchType.LAZY)
   @JoinColumn(name = "department_id")
   private Department department;
   ```

3. Create `DepartmentRepository` extending `JpaRepository<Department, Long>`.

4. Write a service method that **intentionally triggers** the exception:
   ```java
   // No @Transactional here — that's intentional for this exercise
   public String getDepartmentNameForStudent(Long studentId) {
       Student student = studentRepo.findById(studentId).orElseThrow();
       // The findById() transaction ended. Session is closed.
       return student.getDepartment().getName();  // ← should crash here
   }
   ```

5. Call it from a controller and observe the error.

6. Then fix it using **both** approaches:
   - Fix A: Add `@Transactional`
   - Fix B: Use JOIN FETCH in the repository

<details>
<summary>Solution (try first)</summary>

```java
// Repository method for Fix B:
@Query("SELECT s FROM Student s LEFT JOIN FETCH s.department WHERE s.id = :id")
Optional<Student> findByIdWithDepartment(@Param("id") Long id);
```

```java
// Fix A: @Transactional
@Transactional(readOnly = true)
public String getDepartmentNameForStudent(Long studentId) {
    Student student = studentRepo.findById(studentId).orElseThrow();
    return student.getDepartment() != null ? student.getDepartment().getName() : "No department";
}

// Fix B: JOIN FETCH (better for read endpoints)
public String getDepartmentNameForStudent_v2(Long studentId) {
    Student student = studentRepo.findByIdWithDepartment(studentId).orElseThrow();
    return student.getDepartment() != null ? student.getDepartment().getName() : "No department";
}
```

</details>

---

## Exercise 3: Observe the N+1 problem

**Goal:** see N+1 happen in the logs, then eliminate it.

**Setup:** create a few departments and students via your API.

1. Write a service method that lists all students with their department name:
   ```java
   @Transactional(readOnly = true)
   public List<String> listStudentsWithDepartment() {
       return studentRepo.findAll()
                         .stream()
                         .map(s -> s.getName() + " - " + 
                              (s.getDepartment() != null ? s.getDepartment().getName() : "none"))
                         .collect(Collectors.toList());
   }
   ```

2. Enable SQL logging and call this. Count the SQL queries.

3. If you have 5 students, you should see 6 queries (1 for students + 5 for departments).

4. Fix it with a JOIN FETCH:
   ```java
   // Add to StudentRepository:
   @Query("SELECT s FROM Student s LEFT JOIN FETCH s.department")
   List<Student> findAllWithDepartment();
   ```

5. Update the service to use the new repository method and confirm: now only 1 SQL query.

<details>
<summary>Solution (try first)</summary>

```java
// StudentRepository:
@Query("SELECT s FROM Student s LEFT JOIN FETCH s.department")
List<Student> findAllWithDepartment();

// StudentService:
@Transactional(readOnly = true)
public List<String> listStudentsWithDepartment() {
    return studentRepo.findAllWithDepartment()  // one query
                      .stream()
                      .map(s -> s.getName() + " - " +
                           (s.getDepartment() != null ? s.getDepartment().getName() : "none"))
                      .collect(Collectors.toList());
}
```

</details>

---

## Exercise 4: Rollback on exception

**Goal:** verify that @Transactional rolls back when an exception is thrown.

**Instructions:**

1. Write a method that:
   - Creates a student successfully (save to DB)
   - Then throws a RuntimeException
   - Has `@Transactional`

2. After calling it, verify the student was NOT created (the rollback worked).

3. Then try the same but throw a checked exception — verify the student WAS created (no rollback by default).

4. Fix the checked exception case by adding `rollbackFor`.

<details>
<summary>Solution (try first)</summary>

```java
// StudentService:
@Transactional
public void createAndFail(CreateStudentRequest request) {
    studentRepo.save(toEntity(request));
    // Student saved to DB (within this transaction)
    
    throw new RuntimeException("Intentional failure");
    // Transaction rolls back → student not persisted
}

// Test: call createAndFail, then call findAll → list should be empty
```

```java
// Checked exception — does NOT roll back by default:
@Transactional
public void createAndFailChecked(CreateStudentRequest request) throws Exception {
    studentRepo.save(toEntity(request));
    throw new Exception("Checked exception");
    // Student IS persisted because checked exceptions don't trigger rollback
}

// Fixed version:
@Transactional(rollbackFor = Exception.class)
public void createAndFailCheckedFixed(CreateStudentRequest request) throws Exception {
    studentRepo.save(toEntity(request));
    throw new Exception("Checked exception");
    // Now rolls back because rollbackFor includes Exception
}
```

</details>

---

## Check your understanding

After completing these exercises:

1. Why does removing `@Transactional` from `updateName` break dirty checking?
2. What closes the Hibernate session in a `@Transactional` method?
3. If 100 students each have a department, how many SQL queries does the N+1 version run vs the JOIN FETCH version?
4. If a `@Transactional` method calls a `@Transactional(propagation = REQUIRES_NEW)` method, and the outer one rolls back — does the inner one also roll back?
5. Where would you put SQL logging in production? (Hint: not `show-sql=true` — that goes to stdout, not the log file)

---

➡️ Module 03 complete. Next: [Module 04 — Configuration at Scale](../04-configuration/README.md)
