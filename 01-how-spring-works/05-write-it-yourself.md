# 05 — Write It Yourself

> This is where you actually write code. Read the instructions, then write the code **without looking at the solution**. Only check the solution after you've tried.

---

## Setup: Create the Spring Boot project

Go to [https://start.spring.io](https://start.spring.io) and generate a project with:

```
Project:      Maven
Language:     Java
Spring Boot:  3.x (latest stable)
Group:        com.example
Artifact:     student-api
Name:         student-api

Dependencies:
  - Spring Web
  - Spring Data JPA
  - H2 Database (in-memory, for now)
  - Lombok
  - Validation
```

Download and open in IntelliJ IDEA.

Your project structure will look like:

```
student-api/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/studentapi/
│       │       └── StudentApiApplication.java
│       └── resources/
│           └── application.properties
└── pom.xml
```

---

## Exercise 1: Create the package structure

**Goal:** Set up the correct package structure before writing any beans.

Create these packages under `com.example.studentapi`:
- `controller`
- `service`
- `repository`
- `model`
- `config`

In IntelliJ: right-click the `studentapi` package → New → Package.

---

## Exercise 2: Create your first bean

**Goal:** Create a simple `@Service` bean and verify Spring manages it.

**Instructions:**

1. In the `service` package, create `GreetingService.java`
2. Annotate it with `@Service`
3. Add a method `getGreeting()` that returns `"Hello from Spring!"`
4. In `StudentApiApplication.java`, get this bean from the Spring context and print its greeting

**Hint for step 4:**

```java
@SpringBootApplication
public class StudentApiApplication {
    
    public static void main(String[] args) {
        ApplicationContext context = SpringApplication.run(StudentApiApplication.class, args);
        
        // Get the bean from the context:
        GreetingService greetingService = context.getBean(GreetingService.class);
        System.out.println(greetingService.getGreeting());
    }
}
```

**Expected output when you run:**
```
Hello from Spring!
```

<details>
<summary>Solution (try first)</summary>

```java
// service/GreetingService.java
package com.example.studentapi.service;

import org.springframework.stereotype.Service;

@Service
public class GreetingService {
    
    public String getGreeting() {
        return "Hello from Spring!";
    }
}
```

</details>

---

## Exercise 3: Inject one bean into another

**Goal:** Practice constructor injection.

**Instructions:**

1. Create `MessageFormatterService.java` in the `service` package
2. Annotate it with `@Service` and `@RequiredArgsConstructor`
3. Inject `GreetingService` as a `private final` field
4. Add a method `getFormattedMessage(String name)` that returns:
   `"[STUDENT API] Hello, {name}! -- " + greetingService.getGreeting()`
5. In `StudentApiApplication.main`, get `MessageFormatterService` and call it with your name

**Expected output:**
```
[STUDENT API] Hello, Nimisha! -- Hello from Spring!
```

<details>
<summary>Solution (try first)</summary>

```java
// service/MessageFormatterService.java
package com.example.studentapi.service;

import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;

@Service
@RequiredArgsConstructor
public class MessageFormatterService {
    
    private final GreetingService greetingService;
    
    public String getFormattedMessage(String name) {
        return "[STUDENT API] Hello, " + name + "! -- " + greetingService.getGreeting();
    }
}
```

</details>

---

## Exercise 4: Use `@Value`

**Goal:** Inject a property from `application.properties`.

**Instructions:**

1. In `src/main/resources/application.properties`, add:
   ```
   app.name=Student Management API
   app.version=1.0.0
   ```

2. Create `AppInfoService.java` in the `service` package
3. Inject both properties using `@Value`
4. Add a method `getInfo()` that returns `"{app.name} v{app.version}"`
5. Print the result in main

**Expected output:**
```
Student Management API v1.0.0
```

<details>
<summary>Solution (try first)</summary>

```java
// service/AppInfoService.java
package com.example.studentapi.service;

import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

@Service
public class AppInfoService {
    
    @Value("${app.name}")
    private String appName;
    
    @Value("${app.version}")
    private String appVersion;
    
    public String getInfo() {
        return appName + " v" + appVersion;
    }
}
```

</details>

---

## Exercise 5: Use `@PostConstruct`

**Goal:** Run initialization code after the bean is created.

**Instructions:**

1. Create `StartupLogService.java` in the `service` package
2. Add `@Slf4j` and `@Service`
3. Inject `AppInfoService`
4. Add a `@PostConstruct` method that logs: `"Application started: {info}"`
5. Run the app — you should see the log message during startup, before your main code runs

**Expected log line:**
```
INFO  c.e.s.service.StartupLogService - Application started: Student Management API v1.0.0
```

<details>
<summary>Solution (try first)</summary>

```java
// service/StartupLogService.java
package com.example.studentapi.service;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import javax.annotation.PostConstruct;

@Slf4j
@Service
@RequiredArgsConstructor
public class StartupLogService {
    
    private final AppInfoService appInfoService;
    
    @PostConstruct
    public void logStartup() {
        log.info("Application started: {}", appInfoService.getInfo());
    }
}
```

</details>

---

## What you should understand after these exercises

After doing all 5 exercises, you should be able to answer:

1. What does `@Service` do — exactly what does Spring do when it sees it?
2. Why is `@RequiredArgsConstructor` + `private final` better than `@Autowired` on a field?
3. Where does `@Value("${app.name}")` get its value from?
4. When does `@PostConstruct` run relative to the constructor?
5. If you create an object with `new GreetingService()` instead of using `@Autowired`, what won't work?

If you can answer all five without looking at notes: Module 01 is done.

---

## Common issues

```
"Cannot autowire. No beans of type X found":
  → X doesn't have @Component / @Service / @Repository
  → Or X is in the wrong package (outside component scan root)

"Field injection is not recommended":
  → IntelliJ warning. Switch to constructor injection (@RequiredArgsConstructor + final).

"@Value annotation injects null":
  → Check the property name in application.properties matches exactly
  → The class must be a Spring bean (@Service etc.) — @Value doesn't work
     on plain objects created with new
```

---

➡️ Module 01 complete. Next: [Module 02 — Layers](../02-layers/README.md)
