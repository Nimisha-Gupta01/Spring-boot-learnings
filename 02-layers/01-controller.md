# 01 — Controller Layer

> The controller is the **front door** of your application. It handles HTTP. That's its only job.

---

## What a controller does

```
1. Receives an HTTP request
2. Extracts data from it (path variables, query params, request body)
3. Validates the input (or delegates validation to @Valid)
4. Calls the service with the extracted data
5. Returns the result as an HTTP response
```

That's it. If you see any database calls, business logic, or complex calculations in a controller, that's a code smell.

---

## A clean controller

```java
@Slf4j
@RestController
@RequestMapping("/api/students")
@RequiredArgsConstructor
public class StudentController {
    
    private final StudentService studentService;  // the only dependency
    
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
    
    @PutMapping("/{id}")
    public StudentResponse updateStudent(
            @PathVariable Long id,
            @Valid @RequestBody UpdateStudentRequest request) {
        return studentService.update(id, request);
    }
    
    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void deleteStudent(@PathVariable Long id) {
        studentService.delete(id);
    }
}
```

**What to notice:**
- One dependency: the service
- Each method does exactly: get input → call service → return result
- No if/else, no calculations, no database calls
- `@Valid` on `@RequestBody` triggers automatic validation

---

## DTOs: Request and Response objects

You'll see classes like `CreateStudentRequest` and `StudentResponse` everywhere in production code. These are **DTOs** (Data Transfer Objects).

**Why not just use the entity directly?**

```java
// WRONG — exposing your entity directly
@PostMapping
public Student createStudent(@RequestBody Student student) {
    return studentRepo.save(student);  // terrible for many reasons
}
```

Problems with exposing entities:
1. The API is coupled to your database schema — rename a column, break the API
2. Users can send fields they shouldn't set (like `id`, `createdAt`)
3. You might accidentally return password hashes, internal flags, etc.

**The correct pattern:**

```java
// What the client SENDS (create request)
public class CreateStudentRequest {
    
    @NotBlank(message = "Name is required")
    private String name;
    
    @Email(message = "Must be a valid email")
    private String email;
    
    @Min(value = 18, message = "Must be at least 18")
    private int age;
}

// What the client RECEIVES (response)
public class StudentResponse {
    private Long id;
    private String name;
    private String email;
    // Note: no password, no internal flags, no extra fields
}
```

The service translates between the DTO and the entity. The controller never sees the entity.

---

## Reading controllers in a big codebase

When you find a controller in production code, here's what to look for:

```java
@Slf4j
@RestController
@RequestMapping("/api/v2/suppliers")
@RequiredArgsConstructor
@Tag(name = "Supplier API", description = "Supplier management endpoints")  // Swagger annotation
public class SupplierController {

    private final SupplierService supplierService;
    
    @GetMapping("/high-risk")
    @PreAuthorize("hasRole('RISK_MANAGER')")  // security: only risk managers
    public ResponseEntity<List<SupplierRiskDto>> getHighRiskSuppliers(
            @RequestParam(defaultValue = "0.7") double threshold,
            @RequestParam(defaultValue = "0") int page,
            @RequestParam(defaultValue = "20") int size) {
        
        return ResponseEntity.ok(
            supplierService.findHighRiskSuppliers(threshold, page, size)
        );
    }
}
```

**Reading this:**
- `@RequestMapping("/api/v2/suppliers")` → base URL is `/api/v2/suppliers`
- `@GetMapping("/high-risk")` → full URL is `GET /api/v2/suppliers/high-risk`
- `@RequestParam(defaultValue = "0.7")` → query param `?threshold=0.9`, default 0.7
- `@PreAuthorize(...)` → Spring Security annotation, only specific roles can access
- `ResponseEntity<...>` → more control over HTTP response (status code, headers)
- The method: extracts 3 query params, passes them all to the service, returns `200 OK`

**Where to look next:** find `SupplierService`, find `findHighRiskSuppliers` — that's where the logic is.

---

## `ResponseEntity<T>` vs returning the type directly

```java
// Simple return — Spring sets 200 OK automatically
@GetMapping("/{id}")
public StudentResponse getStudent(@PathVariable Long id) {
    return studentService.findById(id);
}

// ResponseEntity — when you need to control status code, headers, etc.
@GetMapping("/{id}")
public ResponseEntity<StudentResponse> getStudent(@PathVariable Long id) {
    StudentResponse student = studentService.findById(id);
    return ResponseEntity.ok(student);  // 200 OK with body
    
    // Other common patterns:
    // return ResponseEntity.created(location).body(newStudent);  // 201 Created
    // return ResponseEntity.noContent().build();                  // 204 No Content
    // return ResponseEntity.notFound().build();                   // 404 Not Found
}
```

Production code uses `ResponseEntity<T>` often because it's explicit about status codes. Both work.

---

## Common mistakes in controllers

```
MISTAKE 1: Business logic in the controller

  @PostMapping("/enroll")
  public void enrollStudent(@PathVariable Long studentId, @PathVariable Long courseId) {
      
      // WRONG — this logic belongs in the service
      Student student = studentRepo.findById(studentId).orElseThrow();
      Course course = courseRepo.findById(courseId).orElseThrow();
      
      if (course.getEnrolledCount() >= course.getMaxCapacity()) {
          throw new RuntimeException("Course is full");
      }
      
      student.getCourses().add(course);
      course.setEnrolledCount(course.getEnrolledCount() + 1);
      studentRepo.save(student);
      courseRepo.save(course);
  }
  
  // The controller should just be:
  // enrollmentService.enroll(studentId, courseId);


MISTAKE 2: Calling the repository directly from the controller

  @RestController
  @RequiredArgsConstructor
  public class StudentController {
      
      private final StudentRepository studentRepo;  // WRONG
      private final StudentService studentService;
      
      // Controller should only talk to the service, never the repo directly


MISTAKE 3: Returning entities (not DTOs)

  @GetMapping("/{id}")
  public Student getStudent(@PathVariable Long id) {  // WRONG — returns entity
      return studentRepo.findById(id).orElseThrow();
  }
```

---

## Summary

```
CONTROLLER'S JOB:
  Receive HTTP → extract input → validate → call service → return response

DOES NOT DO:
  Business logic, database calls, complex calculations

ALWAYS HAS:
  @RestController, @RequestMapping, @RequiredArgsConstructor
  One dependency: the Service (never the Repository)

DTOs:
  CreateXxxRequest   — what the client sends in
  XxxResponse        — what the client gets back
  Never return entities from controllers
```

➡️ Next: [02-service.md](02-service.md)
