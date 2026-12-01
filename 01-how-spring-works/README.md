# Module 01 — How Spring Actually Works

> Before writing any real Spring code, you need to understand what Spring is **doing** when you run your application. Without this, annotations feel like magic and big codebases feel impossible to read.

---

## Files in this module

| File | What it covers |
|------|----------------|
| [01-ioc-and-beans.md](01-ioc-and-beans.md) | What IoC is, what a bean is, how Spring manages objects |
| [02-annotations-explained.md](02-annotations-explained.md) | Every annotation you'll see in production code, explained |
| [03-dependency-injection.md](03-dependency-injection.md) | `@Autowired`, constructor injection, why DI exists |
| [04-bean-lifecycle.md](04-bean-lifecycle.md) | What happens when Spring starts up — step by step |
| [05-write-it-yourself.md](05-write-it-yourself.md) | The code you'll write in this module |

---

## The core mental model

```
WITHOUT SPRING (what you do manually):

  StudentService studentService = new StudentService();
  StudentRepository repo = new StudentRepository(dataSource);
  studentService.setRepository(repo);
  EmailService emailService = new EmailService(smtpConfig);
  studentService.setEmailService(emailService);
  
  // You are responsible for creating and wiring every object.
  // In a large app: hundreds of objects, complex dependencies.
  // This is YOUR problem.


WITH SPRING:

  @Service
  public class StudentService {
      
      @Autowired
      private StudentRepository repo;
      
      @Autowired
      private EmailService emailService;
  }
  
  // Spring creates StudentService, StudentRepository, EmailService.
  // Spring wires them together.
  // You just declare what you need.
  // This is SPRING'S problem.


THE NAME FOR THIS:

  Inversion of Control (IoC):
  
  WITHOUT IoC: YOUR code controls object creation.
  WITH IoC:    SPRING controls object creation.
  
  You "invert" who is in control.
  
  Spring is an "IoC container" — a container that manages objects.
```

---

## What to expect in this module

After this module you will be able to:
- Look at any Spring class and understand what Spring is doing with it
- Know why `@Autowired` works without `new`
- Understand what "bean" means every time you see it in logs or docs
- Read a Spring application startup log and know what's happening

➡️ Start with [01-ioc-and-beans.md](01-ioc-and-beans.md)
