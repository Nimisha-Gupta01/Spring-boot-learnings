# 03 — Repository Layer

> The repository's only job is talking to the database. No business logic, no decisions — just read and write.

---

## What JpaRepository gives you for free

In modern Spring, repositories are interfaces that extend `JpaRepository`. Spring generates the implementation automatically at startup.

```java
// That's the entire repository.
// Spring generates all the standard CRUD operations.
@Repository
public interface StudentRepository extends JpaRepository<Student, Long> {
    // Spring generates:
    //   save(Student)             → INSERT or UPDATE
    //   findById(Long)            → SELECT by id
    //   findAll()                 → SELECT all
    //   existsById(Long)          → SELECT COUNT > 0
    //   deleteById(Long)          → DELETE by id
    //   count()                   → SELECT COUNT(*)
    //   ... and more
}
```

The two type parameters: `JpaRepository<Student, Long>`
- `Student` → the entity this repository manages
- `Long` → the type of the entity's primary key (the `@Id` field)

---

## Query methods: Spring reads the method name

The most powerful feature: Spring can generate a query just from the method name.

```java
@Repository
public interface StudentRepository extends JpaRepository<Student, Long> {
    
    // "Find by email"
    // Spring generates: SELECT * FROM students WHERE email = ?
    Optional<Student> findByEmail(String email);
    
    // "Find all where age is greater than"
    // Spring generates: SELECT * FROM students WHERE age > ?
    List<Student> findByAgeGreaterThan(int age);
    
    // "Exists by email"
    // Spring generates: SELECT COUNT(*) > 0 FROM students WHERE email = ?
    boolean existsByEmail(String email);
    
    // "Find all by department name, ordered by name ascending"
    List<Student> findByDepartmentNameOrderByNameAsc(String departmentName);
    
    // "Find by name containing (like search)"
    List<Student> findByNameContainingIgnoreCase(String namePart);
    
    // "Count by department"
    long countByDepartmentId(Long departmentId);
    
    // "Delete by email"
    void deleteByEmail(String email);
}
```

**The naming rules:**
```
findBy{Field}                 → WHERE field = ?
findBy{Field}And{Field2}      → WHERE field = ? AND field2 = ?
findBy{Field}Or{Field2}       → WHERE field = ? OR field2 = ?
findBy{Field}GreaterThan      → WHERE field > ?
findBy{Field}LessThan         → WHERE field < ?
findBy{Field}Between          → WHERE field BETWEEN ? AND ?
findBy{Field}IsNull           → WHERE field IS NULL
findBy{Field}Containing       → WHERE field LIKE '%?%'
findBy{Field}StartingWith     → WHERE field LIKE '?%'
OrderBy{Field}Asc/Desc        → ORDER BY field ASC/DESC
existsBy{Field}               → SELECT COUNT > 0
countBy{Field}                → SELECT COUNT(*)
deleteBy{Field}               → DELETE
```

---

## When method names get too long: use `@Query`

For complex queries, write JPQL (JPA Query Language) or native SQL directly:

```java
@Repository
public interface StudentRepository extends JpaRepository<Student, Long> {
    
    // JPQL (uses entity/field names, not table/column names)
    @Query("SELECT s FROM Student s WHERE s.age BETWEEN :minAge AND :maxAge ORDER BY s.name")
    List<Student> findByAgeBetween(@Param("minAge") int min, @Param("maxAge") int max);
    
    // Native SQL (uses actual table/column names)
    @Query(value = "SELECT * FROM students WHERE department_id = :deptId LIMIT :limit", 
           nativeQuery = true)
    List<Student> findTopStudentsByDepartment(@Param("deptId") Long deptId, 
                                              @Param("limit") int limit);
    
    // Pagination with custom query
    @Query("SELECT s FROM Student s WHERE s.gpa >= :minGpa")
    Page<Student> findHighAchievers(@Param("minGpa") double minGpa, Pageable pageable);
    
    // exists check for email, excluding a specific id (for update validation)
    boolean existsByEmailAndIdNot(String email, Long id);
}
```

---

## Pagination and sorting

Production apps never return "all records". They paginate.

```java
@Repository
public interface StudentRepository extends JpaRepository<Student, Long> {
    // This method signature alone enables pagination and sorting:
    Page<Student> findByDepartmentId(Long departmentId, Pageable pageable);
}

// In the service:
@Service
@RequiredArgsConstructor
public class StudentService {
    
    private final StudentRepository studentRepo;
    
    public Page<StudentResponse> findByDepartment(Long deptId, int page, int size) {
        Pageable pageable = PageRequest.of(
            page,                        // page number (0-based)
            size,                        // items per page
            Sort.by("name").ascending()  // ORDER BY name ASC
        );
        
        return studentRepo.findByDepartmentId(deptId, pageable)
                          .map(this::toResponse);
    }
}
```

```
Page<T> gives you:
  .getContent()        → the actual items (List<T>)
  .getTotalElements()  → total count in the database
  .getTotalPages()     → how many pages there are
  .getNumber()         → current page number
  .isFirst()           → boolean
  .isLast()            → boolean
```

---

## Reading repositories in a big codebase

```java
@Repository
public interface SupplierRepository extends JpaRepository<Supplier, String> {
    
    // The id type is String here (not Long) — Supplier uses String ids (like UUIDs)
    
    Optional<Supplier> findByExternalId(String externalId);
    
    List<Supplier> findByCountryCodeAndActiveTrue(String countryCode);
    
    Page<Supplier> findByRiskScoreGreaterThan(double threshold, Pageable pageable);
    
    @Query("SELECT s FROM Supplier s " +
           "WHERE s.lastEvaluatedAt < :cutoff " +
           "AND s.active = true " +
           "ORDER BY s.lastEvaluatedAt ASC")
    List<Supplier> findSuppliersNeedingEvaluation(@Param("cutoff") Instant cutoff);
    
    @Modifying
    @Transactional
    @Query("UPDATE Supplier s SET s.riskScore = :score, s.lastEvaluatedAt = :time " +
           "WHERE s.id = :id")
    int updateRiskScore(@Param("id") String id, 
                        @Param("score") double score, 
                        @Param("time") Instant time);
}
```

**New things here:**
- `JpaRepository<Supplier, String>` → String primary key (UUID as String)
- `findByCountryCodeAndActiveTrue` → AND with a boolean field (suffix `True` = `= true`)
- `@Modifying` + `@Transactional` → required for UPDATE/DELETE queries (not SELECT)
- `@Modifying` returns `int` = number of rows affected

---

## What repositories do NOT do

```
NO business logic:

  // WRONG in a repository
  public Student findOrCreate(String email, String name) {
      return findByEmail(email).orElseGet(() -> {
          Student s = new Student();
          s.setEmail(email);
          s.setName(name);
          return save(s);  // "find or create" is business logic — belongs in service
      });
  }
  
  
NO calls to other repositories:

  // WRONG
  public void enrollStudentInCourse(Long studentId, Long courseId) {
      // repositories don't know about other repositories
  }
  // This belongs in the service.


NO calls to services:

  // Repositories are the bottom of the dependency chain.
  // Nothing below them.
```

---

## Summary

```
REPOSITORY'S JOB:
  Read from and write to the database.
  Nothing else.

EXTEND:
  JpaRepository<EntityClass, IdType>
  — gives you save, findById, findAll, deleteById, etc. for free

QUERY METHODS:
  findBy{Field}...   → Spring generates the SQL from the method name
  @Query(...)        → write JPQL or native SQL for complex queries

PAGINATION:
  Add Pageable to any method signature
  Use PageRequest.of(page, size, Sort.by(...)) in the service

DOES NOT DO:
  Business logic, calls to services, calls to other repositories
```

➡️ Next: [04-entity.md](04-entity.md)
