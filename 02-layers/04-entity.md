# 04 — Entity Layer

> An entity is a Java class that maps to a database table. Each instance of the class = one row in the table.

---

## A basic entity

```java
@Entity
@Table(name = "students")
@Getter
@Setter
@NoArgsConstructor
public class Student {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    @Column(name = "full_name", nullable = false, length = 100)
    private String name;
    
    @Column(unique = true, nullable = false)
    private String email;
    
    @Column(nullable = false)
    private int age;
    
    @CreatedDate
    @Column(updatable = false)
    private Instant createdAt;
    
    @LastModifiedDate
    private Instant updatedAt;
}
```

**Annotation by annotation:**

```
@Entity          → "this class maps to a database table"
                   Required. Without it, JPA ignores the class.

@Table(name = "students")
                 → "the table name is 'students'"
                   Optional — if omitted, table name = class name (lowercase)

@Id              → "this field is the primary key"
                   Every entity must have exactly one @Id field

@GeneratedValue(strategy = GenerationType.IDENTITY)
                 → "let the database generate the id (auto-increment)"
                   Common choices:
                   IDENTITY → auto-increment (MySQL, PostgreSQL)
                   SEQUENCE → database sequence (Oracle, PostgreSQL)
                   UUID     → generate a UUID (use String id instead of Long)

@Column(...)     → configure the column mapping
                   name        → actual column name in the table
                   nullable    → NOT NULL constraint
                   length      → VARCHAR length
                   unique      → UNIQUE constraint
                   updatable   → false = never update this column after insert
```

---

## Lombok on entities

```java
@Entity
@Table(name = "students")
@Getter          // generates getters for all fields
@Setter          // generates setters for all fields
@NoArgsConstructor  // generates no-arg constructor (required by JPA)
@AllArgsConstructor // generates constructor with all fields (optional, useful for tests)
@Builder         // generates a builder pattern (optional, nice for creating entities in tests)
public class Student {
    // ...
}
```

**Why not `@Data` on entities?**

`@Data` = `@Getter` + `@Setter` + `@ToString` + `@EqualsAndHashCode`. 

The `@EqualsAndHashCode` and `@ToString` from `@Data` cause problems with JPA entities (they can trigger lazy loading, cause infinite loops with relationships). Use `@Getter` + `@Setter` + `@NoArgsConstructor` explicitly instead.

---

## Relationships

Entities can reference each other. These map to foreign keys and JOIN tables in the database.

### `@ManyToOne` — many students can be in one department

```java
@Entity
@Table(name = "students")
@Getter @Setter @NoArgsConstructor
public class Student {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String name;
    
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "department_id")
    private Department department;
    
    // This creates a 'department_id' foreign key column in the students table
}
```

### `@OneToMany` — one department has many students

```java
@Entity
@Table(name = "departments")
@Getter @Setter @NoArgsConstructor
public class Department {
    
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String name;
    
    @OneToMany(mappedBy = "department", fetch = FetchType.LAZY)
    private List<Student> students = new ArrayList<>();
    
    // mappedBy = "department" → the Student entity owns this relationship
    // (the foreign key is in the students table, not departments)
}
```

### `@ManyToMany` — students enroll in many courses, courses have many students

```java
@Entity
@Table(name = "students")
@Getter @Setter @NoArgsConstructor
public class Student {
    
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String name;
    
    @ManyToMany(fetch = FetchType.LAZY)
    @JoinTable(
        name = "student_courses",          // the join table
        joinColumns = @JoinColumn(name = "student_id"),
        inverseJoinColumns = @JoinColumn(name = "course_id")
    )
    private Set<Course> courses = new HashSet<>();
}
```

---

## `FetchType.LAZY` vs `FetchType.EAGER`

This is critical to understand — it's the source of many production bugs and performance issues.

```
LAZY (fetch = FetchType.LAZY):
  The related objects are NOT loaded from the database when you load
  the main entity. They're loaded on-demand when you access the field.
  
  Student student = studentRepo.findById(1L).orElseThrow();
  // SQL: SELECT * FROM students WHERE id = 1
  // ← only the student is loaded. department is NOT yet loaded.
  
  student.getDepartment().getName();
  // SQL: SELECT * FROM departments WHERE id = 3
  // ← ONLY NOW does it load the department (lazy)
  
  LAZY is the default for @ManyToOne and @OneToMany.
  Use LAZY unless you have a reason not to.


EAGER (fetch = FetchType.EAGER):
  The related objects are ALWAYS loaded when you load the main entity.
  
  Student student = studentRepo.findById(1L).orElseThrow();
  // SQL: SELECT * FROM students LEFT JOIN departments ... WHERE students.id = 1
  // ← student AND department loaded together
  
  EAGER sounds convenient but causes serious performance problems:
  — You load data you might not need
  — With OneToMany EAGER: loading 100 students loads ALL their courses at once
  
  Avoid EAGER except for well-understood cases.
```

---

## Auditing fields: `@CreatedDate`, `@LastModifiedDate`

Production entities usually have these fields:

```java
@Entity
@Table(name = "students")
@EntityListeners(AuditingEntityListener.class)  // needed for auditing
@Getter @Setter @NoArgsConstructor
public class Student {
    
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    
    private String name;
    private String email;
    
    @CreatedDate
    @Column(nullable = false, updatable = false)
    private Instant createdAt;    // set once on INSERT, never changed
    
    @LastModifiedDate
    @Column(nullable = false)
    private Instant updatedAt;    // updated on every UPDATE
    
    @CreatedBy
    @Column(updatable = false)
    private String createdBy;     // username who created the record
    
    @LastModifiedBy
    private String lastModifiedBy;
}

// Also need this in a @Configuration class to enable JPA auditing:
@Configuration
@EnableJpaAuditing
public class JpaConfig {
    // ...
}
```

---

## Reading entities in a big codebase

```java
@Entity
@Table(name = "suppliers", indexes = {
    @Index(name = "idx_supplier_country", columnList = "country_code"),
    @Index(name = "idx_supplier_external_id", columnList = "external_id", unique = true)
})
@EntityListeners(AuditingEntityListener.class)
@Getter @Setter @NoArgsConstructor
public class Supplier {
    
    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private String id;  // String, because UUID
    
    @Column(name = "external_id", unique = true, nullable = false, length = 50)
    private String externalId;
    
    @Column(nullable = false, length = 200)
    private String name;
    
    @Column(name = "country_code", length = 3)
    private String countryCode;
    
    @Column(name = "risk_score")
    private Double riskScore;
    
    @Column(name = "last_evaluated_at")
    private Instant lastEvaluatedAt;
    
    private boolean active = true;  // default value
    
    @OneToMany(mappedBy = "supplier", cascade = CascadeType.ALL, fetch = FetchType.LAZY)
    private List<SupplierContact> contacts = new ArrayList<>();
    
    @CreatedDate @Column(updatable = false)
    private Instant createdAt;
    
    @LastModifiedDate
    private Instant updatedAt;
}
```

**What you can read:**
- `@GeneratedValue(strategy = GenerationType.UUID)` → UUID as primary key (String type)
- `@Index(...)` → database indexes for performance on those columns
- `Double riskScore` (not `double`) → nullable (primitive `double` can't be null, `Double` can)
- `boolean active = true` → field has a default value
- `@OneToMany(cascade = CascadeType.ALL)` → cascading: if supplier is deleted, contacts are too
- Auditing via `@CreatedDate` and `@LastModifiedDate`

---

## Summary

```
ENTITY'S JOB:
  Represent a database row as a Java object.
  Map fields to columns.
  Define relationships between tables.

REQUIRED ANNOTATIONS:
  @Entity    → JPA recognizes this class
  @Id        → marks the primary key field

COLUMN MAPPING:
  @Column(name, nullable, length, unique, updatable)
  → customize how the field maps to the database column

RELATIONSHIPS:
  @ManyToOne  → many of this, one of that (foreign key on this side)
  @OneToMany  → one of this, many of that (foreign key on other side)
  @ManyToMany → join table between both

FETCH TYPES:
  LAZY (default) → load related data only when accessed — use this
  EAGER          → always load related data — avoid unless intentional

DOES NOT DO:
  Business logic, HTTP handling, calling services
  Entities are just data containers.
```

➡️ Next: [05-write-it-yourself.md](05-write-it-yourself.md)
