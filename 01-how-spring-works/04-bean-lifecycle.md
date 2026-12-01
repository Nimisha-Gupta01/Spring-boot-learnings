# 04 — Bean Lifecycle

> What actually happens between "you run the app" and "the app is ready to handle requests." Understanding this helps you read startup logs and know when things run.

---

## The startup sequence

```
You run: java -jar student-api.jar

STEP 1: Spring creates the ApplicationContext
        (the IoC container that holds all beans)

STEP 2: Spring scans packages for @Component, @Service, etc.

STEP 3: Spring figures out the dependency order
        (which beans need to be created first)

STEP 4: Spring creates beans in the right order
        - First: beans with no dependencies
        - Then: beans that need those
        - Then: beans that need those
        (dependency graph, topological sort)

STEP 5: Spring injects dependencies into each bean

STEP 6: Spring calls @PostConstruct methods
        (your code that runs right after a bean is created)

STEP 7: App is ready — starts accepting HTTP requests


STEP 8 (on shutdown): Spring calls @PreDestroy methods
        (your code that runs before a bean is destroyed)
```

---

## `@PostConstruct` — run code after a bean is created

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class CacheService {
    
    private final ProductRepository productRepo;
    private Map<Long, Product> cache;
    
    @PostConstruct
    public void initCache() {
        // This runs AFTER Spring has injected productRepo
        // but BEFORE the app accepts requests
        
        log.info("Loading product cache...");
        cache = productRepo.findAll()
                           .stream()
                           .collect(Collectors.toMap(Product::getId, p -> p));
        log.info("Cache loaded: {} products", cache.size());
    }
}
```

**Why not use the constructor?**
In the constructor, `productRepo` might not be injected yet (for field injection). `@PostConstruct` runs after all injection is complete — it's safe.

---

## `@PreDestroy` — run code before a bean is destroyed

```java
@Service
@Slf4j
public class ConnectionPoolService {
    
    private DatabaseConnectionPool pool;
    
    @PostConstruct
    public void init() {
        pool = new DatabaseConnectionPool(10);
        log.info("Connection pool initialized");
    }
    
    @PreDestroy
    public void cleanup() {
        // Called when app is shutting down (Ctrl+C, container stop, etc.)
        pool.closeAll();
        log.info("Connection pool closed");
    }
}
```

---

## Reading startup logs

When you start a Spring Boot app, the log looks like this:

```
2026-12-01 10:00:01 INFO  o.s.b.SpringApplication - Starting StudentApiApplication
2026-12-01 10:00:02 INFO  o.s.b.w.e.t.TomcatWebServer - Tomcat initialized with port 8080
2026-12-01 10:00:03 INFO  o.h.e.transaction.jta.platform - HHH000490: Using JtaPlatform...
2026-12-01 10:00:04 INFO  o.s.o.j.LocalContainerEntityManagerFactoryBean - Initialized JPA...
2026-12-01 10:00:05 INFO  o.s.b.w.e.t.TomcatWebServer - Tomcat started on port(s): 8080
2026-12-01 10:00:05 INFO  c.e.s.StudentApiApplication - Started StudentApiApplication in 3.2s
```

What's happening:
- Spring starts, creates the ApplicationContext
- Tomcat (the embedded web server) initializes
- Hibernate (JPA implementation) initializes, connects to database
- Tomcat starts listening on port 8080
- App is ready

If your app fails to start, the error will be somewhere in this log. Common causes:
- Database can't be reached (Hibernate initialization fails)
- Bean can't be created (missing dependency, circular dependency)
- Port 8080 already in use

---

## `@Lazy` — delay bean creation

By default, all beans are created at startup (eager initialization). You can delay a bean's creation until it's first used:

```java
@Service
@Lazy
public class HeavyReportingService {
    // This bean is not created at startup.
    // Created the first time something @Autowires it and uses it.
}
```

Rarely used — but you'll see it in codebases where startup time matters.

---

## Summary

```
LIFECYCLE:
  Startup:  Scan → Create beans (dependency order) → Inject → @PostConstruct
  Shutdown: @PreDestroy → Bean destroyed

@PostConstruct:
  Runs after a bean is fully initialized (all dependencies injected).
  Use for: loading cache, warming up connections, one-time setup.

@PreDestroy:
  Runs before the bean is destroyed (app shutdown).
  Use for: closing connections, flushing buffers, cleanup.

@Lazy:
  Bean not created at startup — created on first use.
  Rarely needed. Mostly you want eager initialization (startup = validate everything).
```

➡️ Next: [05-write-it-yourself.md](05-write-it-yourself.md)
