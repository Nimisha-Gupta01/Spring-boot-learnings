# 02 — Annotations Explained

> When you open a big Spring codebase, every class is covered in annotations. This file explains every annotation you'll commonly see — what it does and why it exists.

---

## The two categories of annotations

```
CATEGORY 1: "MAKE THIS A BEAN"
  Tells Spring: create and manage this class.
  @Component, @Service, @Repository, @RestController, @Controller, @Configuration

CATEGORY 2: "DO SOMETHING TO THIS BEAN / METHOD / FIELD"
  Tells Spring: apply some behavior here.
  @Autowired, @Value, @Transactional, @RequestMapping, @GetMapping, etc.
```

---

## Category 1: Making something a bean

### `@Component`

The base annotation. "Spring, manage this class."

```java
@Component
public class RiskCalculator {
    
    public double calculate(Supplier supplier) {
        // some calculation
    }
}
```

Use `@Component` for utility classes, helpers, calculators — things that don't fit the more specific annotations below.

---

### `@Service`

Exactly the same as `@Component` technically. The difference is **intent** — it signals "this contains business logic."

```java
@Service
public class StudentService {
    
    // Business logic lives here:
    // - validate inputs
    // - call the repository
    // - apply business rules
    // - return results
}
```

In a large codebase, `@Service` helps you quickly understand what a class does. When you see `@Service`, you know: this is where the real logic is.

---

### `@Repository`

Same as `@Component`, but signals "this talks to the database." Also adds automatic exception translation — database-specific exceptions (like `SQLException`) are translated into Spring's exception hierarchy.

```java
@Repository
public class StudentRepository {
    // Database operations
}
```

In practice, you'll mostly see `@Repository` on interfaces that extend `JpaRepository` (covered in Module 03), not on concrete classes.

---

### `@RestController`

A combination of `@Controller` + `@ResponseBody`. "This handles HTTP requests, and all methods return data (not view names)."

```java
@RestController
@RequestMapping("/api/students")
public class StudentController {
    
    @GetMapping("/{id}")
    public Student getStudent(@PathVariable Long id) {
        return studentService.findById(id);
        // Spring automatically converts this to JSON
    }
}
```

`@Controller` alone is for traditional web apps (MVC) where you return HTML templates. For REST APIs, always use `@RestController`.

---

### `@Configuration`

"This class defines beans via methods." Instead of annotating a class with `@Component`, you define bean creation methods.

```java
@Configuration
public class AppConfig {
    
    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
    
    @Bean
    public ObjectMapper objectMapper() {
        ObjectMapper mapper = new ObjectMapper();
        mapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
        return mapper;
    }
}
```

When you see `@Bean` inside a `@Configuration` class, Spring calls that method and registers the returned object as a bean.

**Why use `@Configuration` instead of `@Component`?**

For third-party classes you don't own (like `RestTemplate`, `ObjectMapper`, `DataSource`) — you can't add `@Component` to their source code. So you create a `@Configuration` class and define how to create them.

```
IN A BIG CODEBASE:

  You'll see files like:
  - DatabaseConfig.java
  - SecurityConfig.java
  - CacheConfig.java
  - SwaggerConfig.java
  
  All annotated with @Configuration.
  Each one configures a part of the application.
  This is how production apps are organized.
```

---

## Category 2: Behavior annotations

### `@Autowired`

"Inject a bean of this type here."

```java
@Service
public class StudentService {
    
    @Autowired
    private StudentRepository repo;  // Spring injects this
}
```

Can go on:
- **Fields** (most common, least recommended — see Module 01's dependency injection file)
- **Constructor** (best practice)
- **Setter method**

---

### `@Value`

"Inject a value from application properties here."

```java
@Service
public class EmailService {
    
    @Value("${email.smtp.host}")
    private String smtpHost;
    
    @Value("${email.smtp.port}")
    private int smtpPort;
    
    @Value("${email.from.address}")
    private String fromAddress;
}
```

The `${email.smtp.host}` reads from `application.properties` or `application.yml`:

```yaml
# application.yml
email:
  smtp:
    host: smtp.gmail.com
    port: 587
  from:
    address: noreply@company.com
```

In a large codebase you'll see `@Value` everywhere for configuration. This is how settings move from code to config files.

---

### `@Transactional`

"Wrap this method (or all methods in this class) in a database transaction."

```java
@Service
public class EnrollmentService {
    
    @Transactional
    public void enrollStudent(Long studentId, Long courseId) {
        // If anything in here throws an exception:
        // ALL database changes are rolled back automatically.
        
        studentRepo.addCourse(studentId, courseId);     // step 1
        courseRepo.decrementAvailableSeats(courseId);   // step 2
        billingService.chargeStudent(studentId);         // step 3
        
        // If step 3 fails, steps 1 and 2 are undone.
        // Without @Transactional: student enrolled but seat not decremented.
    }
}
```

```
READING @Transactional IN A BIG CODEBASE:

  When you see @Transactional on a method, it means:
  "this operation must fully succeed or fully fail — no partial state."
  
  It's a signal that multiple database operations happen together
  and they must be consistent.
  
  Very common in banking, inventory, enrollment — anywhere
  "partial completion" would corrupt data.
```

---

### `@RequestMapping`, `@GetMapping`, `@PostMapping`, etc.

Map HTTP requests to methods.

```java
@RestController
@RequestMapping("/api/students")  // base path for all methods in this class
public class StudentController {
    
    @GetMapping                    // GET /api/students
    public List<Student> getAll() { ... }
    
    @GetMapping("/{id}")           // GET /api/students/42
    public Student getById(@PathVariable Long id) { ... }
    
    @PostMapping                   // POST /api/students
    public Student create(@RequestBody Student student) { ... }
    
    @PutMapping("/{id}")           // PUT /api/students/42
    public Student update(@PathVariable Long id, @RequestBody Student student) { ... }
    
    @DeleteMapping("/{id}")        // DELETE /api/students/42
    public void delete(@PathVariable Long id) { ... }
}
```

---

### `@PathVariable`, `@RequestParam`, `@RequestBody`

These extract data from the HTTP request.

```java
// URL: GET /api/students/42
@GetMapping("/{id}")
public Student getById(@PathVariable Long id) {
    // id = 42
}

// URL: GET /api/students?page=2&size=20
@GetMapping
public Page<Student> getAll(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "10") int size) {
    // page = 2, size = 20
}

// POST /api/students  with body: {"name": "Nimisha", "email": "n@example.com"}
@PostMapping
public Student create(@RequestBody Student student) {
    // student.name = "Nimisha", student.email = "n@example.com"
    // Spring automatically parsed the JSON into a Student object
}
```

---

### `@Entity`, `@Table`, `@Column`, `@Id`

JPA annotations for database mapping (covered deeply in Module 03):

```java
@Entity
@Table(name = "students")  // maps to "students" table in database
public class Student {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "full_name", nullable = false, length = 100)
    private String name;
    
    @Column(unique = true)
    private String email;
}
```

---

### `@Slf4j` (Lombok)

Not a Spring annotation — it's from Lombok. Automatically creates a `log` field.

```java
@Slf4j
@Service
public class StudentService {
    
    public Student findById(Long id) {
        log.info("Finding student with id: {}", id);  // the log field
        // ...
    }
}
```

You'll see `@Slf4j` on almost every class in a production codebase. It's the standard way to add logging without boilerplate.

---

### `@Valid`, `@NotNull`, `@NotBlank`, `@Size`, etc.

Validation annotations (covered in Module 05):

```java
public class CreateStudentRequest {
    
    @NotBlank(message = "Name is required")
    private String name;
    
    @Email(message = "Must be a valid email")
    private String email;
    
    @Min(value = 1, message = "Age must be positive")
    private int age;
}

@PostMapping
public Student create(@Valid @RequestBody CreateStudentRequest request) {
    // If validation fails, Spring automatically returns 400 Bad Request
    // You don't write any validation code yourself
}
```

---

## Reading annotations in a big codebase

Here's a real-looking production class. Read it and understand every annotation:

```java
@Slf4j
@Service
@Transactional(readOnly = true)   // all methods read-only by default
public class SupplierService {

    @Autowired
    private SupplierRepository supplierRepo;

    @Autowired
    private RiskCalculator riskCalculator;

    @Value("${supplier.risk.threshold}")
    private double riskThreshold;

    public List<Supplier> findHighRiskSuppliers() {
        log.info("Fetching suppliers above risk threshold: {}", riskThreshold);
        return supplierRepo.findByRiskScoreGreaterThan(riskThreshold);
    }

    @Transactional   // this one is read-write (overrides class-level)
    public Supplier updateRiskScore(Long supplierId) {
        Supplier supplier = supplierRepo.findById(supplierId)
            .orElseThrow(() -> new NotFoundException("Supplier not found: " + supplierId));
        
        double score = riskCalculator.calculate(supplier);
        supplier.setRiskScore(score);
        
        log.info("Updated risk score for supplier {}: {}", supplierId, score);
        return supplierRepo.save(supplier);
    }
}
```

**What you should be able to read:**
- `@Service` → Spring manages this, it's a business logic class
- `@Transactional(readOnly = true)` → all methods default to read-only transactions (slight performance benefit)
- `@Autowired` on `supplierRepo` and `riskCalculator` → Spring injects these
- `@Value("${supplier.risk.threshold}")` → `riskThreshold` comes from `application.yml`, not hardcoded
- `@Transactional` on `updateRiskScore` → overrides the class-level readOnly, this method writes to DB
- `@Slf4j` → `log` is auto-created by Lombok

---

## Summary

```
MAKE IT A BEAN:
  @Component      generic component
  @Service        business logic
  @Repository     database access
  @RestController HTTP handler (returns data/JSON)
  @Configuration  defines beans via @Bean methods

INJECT DEPENDENCIES:
  @Autowired      inject a Spring bean
  @Value          inject a property value

BEHAVIOR:
  @Transactional  wrap in database transaction
  @RequestMapping / @GetMapping / @PostMapping  map HTTP routes
  @PathVariable   extract from URL path
  @RequestParam   extract from URL query string
  @RequestBody    parse JSON request body

DATABASE MAPPING (JPA):
  @Entity         this class maps to a DB table
  @Id             this field is the primary key
  @Column         configure column mapping

OTHER:
  @Slf4j          add log field (Lombok)
  @Valid          trigger validation on this parameter
```

➡️ Next: [03-dependency-injection.md](03-dependency-injection.md)
