# 02 — Service Layer

> The service layer is where the **rules of your application** live. This is the most important layer to understand when reading a codebase.

---

## What a service does

```
1. Receives data from the controller (via method call, not HTTP)
2. Applies business rules — the "what should happen" logic
3. Coordinates between repositories (and other services)
4. Handles transactions
5. Returns results to the controller
```

The service doesn't know anything about HTTP. It doesn't know about request objects or response status codes. It just receives Java objects and returns Java objects.

---

## A clean service

```java
@Slf4j
@Service
@RequiredArgsConstructor
public class StudentService {
    
    private final StudentRepository studentRepo;
    private final EmailService emailService;
    
    public List<StudentResponse> findAll() {
        return studentRepo.findAll()
                          .stream()
                          .map(this::toResponse)
                          .collect(Collectors.toList());
    }
    
    public StudentResponse findById(Long id) {
        Student student = studentRepo.findById(id)
            .orElseThrow(() -> new StudentNotFoundException("Student not found: " + id));
        return toResponse(student);
    }
    
    @Transactional
    public StudentResponse create(CreateStudentRequest request) {
        // Business rule: email must be unique
        if (studentRepo.existsByEmail(request.getEmail())) {
            throw new DuplicateEmailException("Email already registered: " + request.getEmail());
        }
        
        Student student = toEntity(request);
        Student saved = studentRepo.save(student);
        
        // Business rule: send welcome email after registration
        emailService.sendWelcomeEmail(saved.getEmail(), saved.getName());
        
        log.info("Created student: {} ({})", saved.getName(), saved.getId());
        return toResponse(saved);
    }
    
    @Transactional
    public StudentResponse update(Long id, UpdateStudentRequest request) {
        Student student = studentRepo.findById(id)
            .orElseThrow(() -> new StudentNotFoundException("Student not found: " + id));
        
        // Update only the fields that were provided
        if (request.getName() != null) student.setName(request.getName());
        if (request.getEmail() != null) {
            if (studentRepo.existsByEmailAndIdNot(request.getEmail(), id)) {
                throw new DuplicateEmailException("Email taken: " + request.getEmail());
            }
            student.setEmail(request.getEmail());
        }
        
        return toResponse(studentRepo.save(student));
    }
    
    @Transactional
    public void delete(Long id) {
        if (!studentRepo.existsById(id)) {
            throw new StudentNotFoundException("Student not found: " + id);
        }
        studentRepo.deleteById(id);
        log.info("Deleted student: {}", id);
    }
    
    // --- Mapping methods (private) ---
    
    private StudentResponse toResponse(Student student) {
        StudentResponse response = new StudentResponse();
        response.setId(student.getId());
        response.setName(student.getName());
        response.setEmail(student.getEmail());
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

---

## `@Transactional` in services

The service layer is where `@Transactional` belongs. It knows which operations must succeed together.

```java
@Transactional
public void enrollStudent(Long studentId, Long courseId) {
    Student student = studentRepo.findById(studentId).orElseThrow();
    Course course = courseRepo.findById(courseId).orElseThrow();
    
    // Business rule: course must have available seats
    if (course.getAvailableSeats() <= 0) {
        throw new CourseFullException("No seats available: " + courseId);
    }
    
    // These two DB operations must both succeed or both fail:
    course.decrementAvailableSeats();   // step 1: reduce seat count
    student.getCourses().add(course);   // step 2: add course to student
    
    courseRepo.save(course);
    studentRepo.save(student);
    
    // If ANYTHING above throws an exception:
    // The transaction is rolled back — no partial state.
}
```

```
TWO COMMON PATTERNS:

  @Transactional(readOnly = true)
  On read-only methods — slight performance benefit, signals intent.
  Good to put on the whole class as default, then override with
  @Transactional for write methods.

  @Transactional
  On write methods — full read-write transaction.
  Any exception causes rollback.
```

---

## Services calling other services

In a big codebase, services often call other services. This is normal and correct — services coordinate work.

```java
@Slf4j
@Service
@RequiredArgsConstructor
public class EnrollmentService {
    
    private final StudentRepository studentRepo;
    private final CourseRepository courseRepo;
    private final EmailService emailService;      // calls another service
    private final BillingService billingService;  // calls another service
    private final AuditService auditService;      // calls another service
    
    @Transactional
    public EnrollmentResult enroll(Long studentId, Long courseId) {
        Student student = studentRepo.findById(studentId).orElseThrow();
        Course course = courseRepo.findById(courseId).orElseThrow();
        
        // Delegate to other services for their specialties:
        billingService.charge(student, course.getPrice());
        emailService.sendEnrollmentConfirmation(student.getEmail(), course.getName());
        auditService.logEnrollment(studentId, courseId);
        
        // Handle the enrollment itself:
        student.getCourses().add(course);
        course.decrementAvailableSeats();
        
        return new EnrollmentResult(studentRepo.save(student), course);
    }
}
```

---

## Reading services in a big codebase

Here's a production-looking service. Practice reading it:

```java
@Slf4j
@Service
@Transactional(readOnly = true)
@RequiredArgsConstructor
public class SupplierRiskService {
    
    private final SupplierRepository supplierRepo;
    private final RiskCalculationEngine riskEngine;
    private final NotificationService notificationService;
    
    @Value("${risk.alert.threshold}")
    private double alertThreshold;
    
    public Page<SupplierRiskDto> getHighRiskSuppliers(double threshold, int page, int size) {
        Pageable pageable = PageRequest.of(page, size, Sort.by("riskScore").descending());
        return supplierRepo.findByRiskScoreGreaterThan(threshold, pageable)
                           .map(this::toDto);
    }
    
    @Transactional  // overrides class-level readOnly = true
    public SupplierRiskDto recalculateRisk(Long supplierId) {
        Supplier supplier = supplierRepo.findById(supplierId)
            .orElseThrow(() -> new SupplierNotFoundException(supplierId));
        
        double oldScore = supplier.getRiskScore();
        double newScore = riskEngine.calculate(supplier);
        
        supplier.setRiskScore(newScore);
        supplier.setLastCalculatedAt(Instant.now());
        supplierRepo.save(supplier);
        
        // Alert if supplier just crossed the threshold
        if (oldScore < alertThreshold && newScore >= alertThreshold) {
            notificationService.sendRiskAlert(supplier, newScore);
            log.warn("Supplier {} crossed risk threshold: {} → {}", 
                     supplierId, oldScore, newScore);
        }
        
        return toDto(supplier);
    }
}
```

**What you can read:**
- `@Transactional(readOnly = true)` on the class → all methods are read-only by default
- `@Transactional` on `recalculateRisk` → this one writes (overrides the class default)
- Three dependencies injected via constructor (`@RequiredArgsConstructor`)
- `@Value` reads threshold from config
- `Page<>` / `Pageable` / `PageRequest` → pagination (returns a page of results, not everything)
- `supplier.setRiskScore(newScore)` without calling `.save()` works because `@Transactional` will commit changes to managed entities on transaction end (this is called "dirty checking" — covered in Module 03)
- ...but `supplierRepo.save(supplier)` is called anyway — explicit is clearer

---

## Common mistakes in services

```
MISTAKE 1: Catching and swallowing exceptions

  @Transactional
  public void processOrder(Long orderId) {
      try {
          // ...
      } catch (Exception e) {
          log.error("Error: " + e.getMessage());  // WRONG — exception swallowed
          // The @Transactional rollback never triggers because no exception
          // propagated out of this method
      }
  }
  
  Fix: let exceptions propagate. Only catch what you can recover from.


MISTAKE 2: Calling repository from controller, not service

  Already covered in controller file. Worth repeating:
  all data access goes through the service. Never directly from the controller.


MISTAKE 3: Returning entities from service methods

  public Student findById(Long id) {  // returns entity — close but not quite right
      return studentRepo.findById(id).orElseThrow();
  }
  
  Preferred: return DTOs/response objects.
  Keeps the entity in the data layer, not floating through the app.
  
  (Some teams do return entities from internal service-to-service calls.
   The key rule: never return entities from service to controller.)
```

---

## Summary

```
SERVICE'S JOB:
  Business logic — the rules of your app
  Coordinate between repositories and other services
  Handle transactions (@Transactional where data must be consistent)

DOES NOT DO:
  Parse HTTP requests, set HTTP status codes
  Directly talk to the database (the repository does that)

ALWAYS HAS:
  @Service, @RequiredArgsConstructor
  Dependencies on repositories and other services
  @Transactional on methods that write to the database

READS LIKE:
  One method = one operation
  Business rules visible as if-checks and exceptions
  Mapping between DTOs and entities
```

➡️ Next: [03-repository.md](03-repository.md)
