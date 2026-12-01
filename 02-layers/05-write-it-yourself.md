# 05 — Write It Yourself

> You built the Spring container layer in Module 01. Now build the full CRUD API with all 4 layers: Controller → Service → Repository → Entity.

---

## Setup

Continue with the same `student-api` project from Module 01.

You should already have:
```
com.example.studentapi/
├── StudentApiApplication.java
├── controller/
├── service/
│   ├── GreetingService.java
│   ├── MessageFormatterService.java
│   ├── AppInfoService.java
│   └── StartupLogService.java
├── repository/
├── model/
└── config/
```

For this module, rename `model` to `entity` (or add a new `entity` package — either is fine).

---

## Exercise 1: Create the Entity

**Goal:** Map the `Student` class to the `students` database table.

**Instructions:**

1. In the `entity` package, create `Student.java`
2. Add these fields: `id` (Long, primary key, auto-increment), `name` (String), `email` (String, unique), `age` (int), `createdAt` (Instant)
3. Add the correct annotations to map it to a table named `students`
4. Use Lombok: add `@Getter`, `@Setter`, `@NoArgsConstructor`

**Hint for `createdAt`:**
```java
@Column(updatable = false)
private Instant createdAt;

// In a real app you'd use @CreatedDate. For now, set it manually in the service.
```

<details>
<summary>Solution (try first)</summary>

```java
// entity/Student.java
package com.example.studentapi.entity;

import jakarta.persistence.*;
import lombok.Getter;
import lombok.NoArgsConstructor;
import lombok.Setter;
import java.time.Instant;

@Entity
@Table(name = "students")
@Getter
@Setter
@NoArgsConstructor
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 100)
    private String name;

    @Column(unique = true, nullable = false)
    private String email;

    @Column(nullable = false)
    private int age;

    @Column(updatable = false)
    private Instant createdAt;
}
```

</details>

---

## Exercise 2: Create the Repository

**Goal:** Create the repository with one custom query method.

**Instructions:**

1. In the `repository` package, create `StudentRepository.java` as an interface
2. Extend `JpaRepository<Student, Long>`
3. Add a method `findByEmail(String email)` that returns `Optional<Student>`
4. Add a method `existsByEmail(String email)` that returns `boolean`

<details>
<summary>Solution (try first)</summary>

```java
// repository/StudentRepository.java
package com.example.studentapi.repository;

import com.example.studentapi.entity.Student;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;
import java.util.Optional;

@Repository
public interface StudentRepository extends JpaRepository<Student, Long> {
    Optional<Student> findByEmail(String email);
    boolean existsByEmail(String email);
}
```

</details>

---

## Exercise 3: Create the DTOs

**Goal:** Create the request and response objects the controller will use.

**Instructions:**

Create a `dto` package and add these classes:

1. `CreateStudentRequest.java` — fields: `name` (String, `@NotBlank`), `email` (String, `@Email`), `age` (int, `@Min(18)`)
2. `StudentResponse.java` — fields: `id` (Long), `name` (String), `email` (String), `age` (int), `createdAt` (Instant)

Use `@Getter @Setter` on both.

<details>
<summary>Solution (try first)</summary>

```java
// dto/CreateStudentRequest.java
package com.example.studentapi.dto;

import jakarta.validation.constraints.*;
import lombok.Getter;
import lombok.Setter;

@Getter
@Setter
public class CreateStudentRequest {

    @NotBlank(message = "Name is required")
    private String name;

    @Email(message = "Must be a valid email")
    @NotBlank(message = "Email is required")
    private String email;

    @Min(value = 18, message = "Age must be at least 18")
    private int age;
}
```

```java
// dto/StudentResponse.java
package com.example.studentapi.dto;

import lombok.Getter;
import lombok.Setter;
import java.time.Instant;

@Getter
@Setter
public class StudentResponse {
    private Long id;
    private String name;
    private String email;
    private int age;
    private Instant createdAt;
}
```

</details>

---

## Exercise 4: Create the Service

**Goal:** Implement the business logic layer.

**Instructions:**

1. In the `service` package, create `StudentService.java`
2. Add these methods:
   - `findAll()` → `List<StudentResponse>`
   - `findById(Long id)` → `StudentResponse` (throw `RuntimeException("Student not found: " + id)` if not found)
   - `create(CreateStudentRequest request)` → `StudentResponse` (check for duplicate email first)
   - `delete(Long id)` → void (throw if not found)
3. Add private mapping methods `toResponse(Student)` and `toEntity(CreateStudentRequest)`
4. In `create()`, set `student.setCreatedAt(Instant.now())` before saving
5. Mark `create` and `delete` with `@Transactional`

<details>
<summary>Solution (try first)</summary>

```java
// service/StudentService.java
package com.example.studentapi.service;

import com.example.studentapi.dto.CreateStudentRequest;
import com.example.studentapi.dto.StudentResponse;
import com.example.studentapi.entity.Student;
import com.example.studentapi.repository.StudentRepository;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.time.Instant;
import java.util.List;
import java.util.stream.Collectors;

@Slf4j
@Service
@RequiredArgsConstructor
public class StudentService {

    private final StudentRepository studentRepo;

    public List<StudentResponse> findAll() {
        return studentRepo.findAll()
                          .stream()
                          .map(this::toResponse)
                          .collect(Collectors.toList());
    }

    public StudentResponse findById(Long id) {
        Student student = studentRepo.findById(id)
            .orElseThrow(() -> new RuntimeException("Student not found: " + id));
        return toResponse(student);
    }

    @Transactional
    public StudentResponse create(CreateStudentRequest request) {
        if (studentRepo.existsByEmail(request.getEmail())) {
            throw new RuntimeException("Email already registered: " + request.getEmail());
        }
        Student student = toEntity(request);
        student.setCreatedAt(Instant.now());
        Student saved = studentRepo.save(student);
        log.info("Created student: {} (id={})", saved.getName(), saved.getId());
        return toResponse(saved);
    }

    @Transactional
    public void delete(Long id) {
        if (!studentRepo.existsById(id)) {
            throw new RuntimeException("Student not found: " + id);
        }
        studentRepo.deleteById(id);
        log.info("Deleted student: {}", id);
    }

    private StudentResponse toResponse(Student student) {
        StudentResponse response = new StudentResponse();
        response.setId(student.getId());
        response.setName(student.getName());
        response.setEmail(student.getEmail());
        response.setAge(student.getAge());
        response.setCreatedAt(student.getCreatedAt());
        return response;
    }

    private Student toEntity(CreateStudentRequest request) {
        Student student = new Student();
        student.setName(request.getName());
        student.setEmail(request.getEmail());
        student.setAge(request.getAge());
        return student;
    }
}
```

</details>

---

## Exercise 5: Create the Controller

**Goal:** Wire up the HTTP endpoints.

**Instructions:**

1. In the `controller` package, create `StudentController.java`
2. Map to base path `/api/students`
3. Add these endpoints:
   - `GET /api/students` → return all students
   - `GET /api/students/{id}` → return one student
   - `POST /api/students` → create a student, return 201 Created
   - `DELETE /api/students/{id}` → delete, return 204 No Content
4. The controller should only talk to `StudentService` — no repository, no entity

<details>
<summary>Solution (try first)</summary>

```java
// controller/StudentController.java
package com.example.studentapi.controller;

import com.example.studentapi.dto.CreateStudentRequest;
import com.example.studentapi.dto.StudentResponse;
import com.example.studentapi.service.StudentService;
import jakarta.validation.Valid;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.*;
import java.util.List;

@Slf4j
@RestController
@RequestMapping("/api/students")
@RequiredArgsConstructor
public class StudentController {

    private final StudentService studentService;

    @GetMapping
    public List<StudentResponse> getAllStudents() {
        return studentService.findAll();
    }

    @GetMapping("/{id}")
    public StudentResponse getStudent(@PathVariable Long id) {
        return studentService.findById(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public StudentResponse createStudent(@Valid @RequestBody CreateStudentRequest request) {
        return studentService.create(request);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deleteStudent(@PathVariable Long id) {
        studentService.delete(id);
    }
}
```

</details>

---

## Test your API

Run the app and test with `curl` or Postman:

```bash
# Create a student
curl -X POST http://localhost:8080/api/students \
  -H "Content-Type: application/json" \
  -d '{"name": "Nimisha", "email": "nimisha@example.com", "age": 22}'

# Get all students
curl http://localhost:8080/api/students

# Get one student
curl http://localhost:8080/api/students/1

# Delete a student
curl -X DELETE http://localhost:8080/api/students/1

# Try to create with invalid data (should get 400 Bad Request)
curl -X POST http://localhost:8080/api/students \
  -H "Content-Type: application/json" \
  -d '{"name": "", "email": "not-an-email", "age": 10}'
```

---

## Check your understanding

After completing all 5 exercises, you should be able to answer:

1. What layer handles HTTP parsing? What layer handles business rules?
2. Why does the controller NOT call the repository directly?
3. What happens if you try to `@Autowired` a plain class you created with `new`?
4. Where does `@Transactional` belong — in the controller, service, or repository?
5. If you need to add a "find students by department" feature, which files do you touch and in what order?

---

## Common issues when running

```
"Could not autowire. No beans of type ... found":
  → Check the annotation (@Service, @Repository) on the missing class
  → Check the class is in the right package (under studentapi)

"Table 'students' already exists" (on restart):
  → Add to application.properties:
     spring.jpa.hibernate.ddl-auto=create-drop   (drop and recreate on each restart)
     OR
     spring.jpa.hibernate.ddl-auto=update         (keep existing data, add missing columns)

"Validation failed" on a valid request:
  → Check @Valid is on the @RequestBody parameter in the controller
  → Check the validation annotations are on the DTO, not the entity

"LazyInitializationException":
  → You accessed a @ManyToOne or @OneToMany field outside a transaction
  → The entity was loaded, then the session closed, then you accessed the lazy field
  → Fix: add @Transactional to the service method, or use a DTO to fetch what you need
```

---

➡️ Module 02 complete. Next: [Module 03 — JPA & Hibernate](../03-jpa-hibernate/README.md)
