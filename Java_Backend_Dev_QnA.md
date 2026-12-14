# Java Backend Developer – Interview Q&A

## Table of Contents
1. [Java 17 / Java 21](#1-java-17--java-21) (Q1–Q25)
2. [Core Java](#2-core-java) (Q26–Q42)
3. [Spring Boot](#3-spring-boot) (Q43–Q65)
4. [REST API](#4-rest-api) (Q66–Q67)
5. [Testing](#5-testing) (Q68–Q72)
6. [Coding Exercises (Streams)](#6-coding-exercises-streams) (Q73–Q81)
7. [Interfaces & Default Methods](#7-interfaces--default-methods) (Q82–Q92)

---

# 1. Java 17 / Java 21

### Q1. Which Java versions have you worked on: Java 8, Java 17, and Java 21?
**A:** Mention the versions you have really used, for how long, and on which projects. Cover any migration or upgrade work (e.g., Java 8 → 17) and the key features you used in each version.

> Example: "I worked on Java 8 for X years (streams, lambdas, Optional), then migrated the project to Java 17 and used records and text blocks. I have explored Java 21 features like virtual threads."

### Q2. How much hands-on experience do you have with Java 17?
**A:** State the approximate duration and the features you used in real code, for example records for DTOs, sealed classes, text blocks, pattern matching for `instanceof`, and switch expressions. Interviewers want project-based experience, not theory.

### Q3. What are the major features introduced in Java 17 and Java 21?
**A:**
- **Java 17 (LTS):** records, sealed classes, pattern matching for `instanceof`, text blocks, switch expressions, enhanced `NullPointerException` messages.
- **Java 21 (LTS):** virtual threads, sequenced collections, pattern matching for `switch`, record patterns.

### Q4. Explain Pattern Matching in Java.
**A:** Pattern matching reduces boilerplate type checks and explicit casting.

**`instanceof` pattern matching (Java 16/17):**
```java
// Before
if (obj instanceof String) {
    String s = (String) obj;
    System.out.println(s.length());
}

// After
if (obj instanceof String s) {
    System.out.println(s.length());
}
```

**Pattern matching for `switch` (Java 21):**
```java
static String describe(Object obj) {
    return switch (obj) {
        case Integer i when i > 10 -> "Big integer: " + i;
        case Integer i             -> "Integer: " + i;
        case String s              -> "String of length " + s.length();
        case null                  -> "null value";
        default                    -> "Unknown";
    };
}
```

### Q5. Explain Virtual Threads.
**A:** Virtual threads (Project Loom, final in Java 21) are lightweight threads managed by the JVM instead of the OS. Many virtual threads are mapped onto a small number of platform (carrier) threads. When a virtual thread blocks on I/O, it is unmounted so the carrier thread can run another one. This makes blocking-style code highly scalable.

```java
// Create a single virtual thread
Thread.startVirtualThread(() -> System.out.println("Hello from virtual thread"));

// Executor that creates one virtual thread per task
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 10_000; i++) {
        executor.submit(() -> {
            Thread.sleep(Duration.ofSeconds(1)); // blocking is cheap
            return "done";
        });
    }
}
```

**Platform vs virtual thread:** a platform thread maps 1:1 to an OS thread (heavy, ~1 MB stack, limited count). A virtual thread is cheap (you can create millions) and is scheduled by the JVM.

### Q6. Why would you use Virtual Threads instead of an Executor with a large thread pool?
**A:**
- Virtual threads are lightweight, so there is no need to size or tune thread pools.
- They improve throughput for **blocking I/O** workloads (DB calls, REST calls).
- Thread-per-request code stays simple, with no reactive complexity.
- They do **not** speed up CPU-bound work, and pooling virtual threads is an anti-pattern.

### Q7. What are Records in Java?
**A:** Records (Java 16+) are compact, immutable data carrier classes. The compiler generates the canonical constructor, accessors, `equals()`, `hashCode()`, and `toString()`. Fields are `private final`.

```java
public record Employee(Long id, String name, double salary) {}

Employee e = new Employee(1L, "Ravi", 50000);
System.out.println(e.name());   // accessor (no "get" prefix)
System.out.println(e);          // Employee[id=1, name=Ravi, salary=50000.0]
```

### Q8. Where have you used Records: DTOs, JPA entities, or other places?
**A:** Records are best suited for DTOs, request/response models, projections, API payloads, value objects, and compound map keys. They are generally **not** ideal as mutable JPA entities.

```java
public record UserResponse(Long id, String name, String email) {}
```

### Q9. Are Records suitable for entities or DTOs?
**A:** **DTOs – yes. Entities – generally no.** JPA entities need a no-arg constructor, mutability, and proxying (lazy loading), and records are final and immutable. Prefer records for DTOs, projections, and value objects.

```java
// Spring Data JPA projection using a record
public record EmployeeSummary(String name, String department) {}

List<EmployeeSummary> findByDepartment(String department);
```

### Q10. How did you implement similar functionality before Records were introduced?
**A:** With a POJO that has `private final` fields, a constructor, getters, `equals()`, `hashCode()`, and `toString()`, or with Lombok `@Value` / `@Data` to cut the boilerplate.

```java
@Value   // Lombok: final fields, getters, equals, hashCode, toString
public class Employee {
    Long id;
    String name;
}
```

### Q11. What methods are automatically generated by a Record?
**A:** Canonical constructor, accessor methods (named after the components), `equals()`, `hashCode()`, and `toString()`.

### Q12. Do Records have getters, setters, no-arg constructors, and final fields by default?
**A:**
- Getters: accessor methods named after the component (`name()`, not `getName()`).
- Setters: **No**, records are immutable.
- No-arg constructor: **No**, unless the component list is empty.
- Final fields: **Yes**.

### Q13. Can we create custom constructors in Record classes?
**A:** Yes. A **compact constructor** can validate or normalize input, and an overloaded custom constructor must delegate to the canonical constructor.

```java
public record Person(String name, int age) {
    // Compact constructor: validation / normalization
    public Person {
        if (age < 0) throw new IllegalArgumentException("Age cannot be negative");
        name = name.trim();
    }

    // Custom constructor must call the canonical one
    public Person(String name) {
        this(name, 0);
    }
}
```

### Q14. Can we create custom methods in Records?
**A:** Yes. Records can have instance methods, static methods, and static fields, but not instance fields beyond the components.

```java
public record Rectangle(double width, double height) {
    public double area() { return width * height; }
    public static Rectangle square(double side) { return new Rectangle(side, side); }
}
```

### Q15. Can a Record implement interfaces?
**A:** Yes. A record can implement interfaces but **cannot extend another class**, because it implicitly extends `java.lang.Record`.

```java
public record Circle(double radius) implements Shape {
    public double area() { return Math.PI * radius * radius; }
}
```

### Q16. Are Records serializable by default?
**A:** No. A record is serializable only if it implements `Serializable`, and its components should also be serializable where required.

```java
public record Point(int x, int y) implements Serializable {}
```

### Q17. What is serialization and why is it needed?
**A:** Serialization converts an object's state into a byte stream so it can be stored (file/DB), transferred over a network, cached, or sent as a message. Deserialization rebuilds the object from the bytes.

```java
// Serialize
try (ObjectOutputStream out = new ObjectOutputStream(new FileOutputStream("user.ser"))) {
    out.writeObject(user);
}
// Deserialize
try (ObjectInputStream in = new ObjectInputStream(new FileInputStream("user.ser"))) {
    User u = (User) in.readObject();
}
```

### Q18. What happens if an object is not serializable?
**A:** Java throws `java.io.NotSerializableException` at runtime when you try to serialize it. Not being serializable does **not** mean it gets "hacked"; security depends on design and validation. Fields can be excluded with `transient`.

```java
class User implements Serializable {
    private String name;
    private transient String password; // not serialized
}
```

### Q19. Explain Sealed Classes in Java.
**A:** Sealed classes and interfaces (Java 17) restrict which classes can extend or implement them using `permits`. This gives controlled inheritance and, with pattern matching, exhaustive `switch` checks.

```java
public sealed interface Shape permits Circle, Square {}
public record Circle(double r) implements Shape {}
public record Square(double side) implements Shape {}
```

### Q20. How do you restrict which classes can extend a Sealed Class?
**A:** Use `sealed` with `permits`. Each permitted subclass must be declared `final`, `sealed`, or `non-sealed`.

```java
public sealed class Vehicle permits Car, Truck, Bike {}

public final class Car extends Vehicle {}
public sealed class Truck extends Vehicle permits HeavyTruck {}
public non-sealed class Bike extends Vehicle {}  // open for further extension
```

### Q21. What external libraries have you used in your projects?
**A:** Mention only what you have actually used, for example Lombok, Jackson, JUnit, Mockito, Spring Boot starters, Apache Commons, MapStruct, Swagger/OpenAPI, Logback/SLF4J.

### Q22. What is a wildcard import (`*`)?
**A:** It imports all types from a package, but **not** its sub-packages.

```java
import java.util.*;      // List, ArrayList, Map ... (not java.util.concurrent.*)
```

### Q23. Which package contains ArrayList?
**A:** `java.util.ArrayList`

### Q24. Is using wildcard imports a good practice?
**A:** Generally no. Prefer explicit imports for readability and to avoid ambiguity (e.g., `java.util.Date` vs `java.sql.Date`).

### Q25. If we use `*` imports, will it impact application performance?
**A:** No. There is no runtime performance impact because imports are resolved at compile time. It is only a readability/ambiguity/maintainability concern.

---

# 2. Core Java

### Q26. What are immutable classes in Java?
**A:** Classes whose state cannot change after creation. To build one: make the class `final`, make fields `private final`, provide no setters, and make defensive copies of mutable fields.

```java
public final class Student {
    private final String name;
    private final List<String> subjects;

    public Student(String name, List<String> subjects) {
        this.name = name;
        this.subjects = new ArrayList<>(subjects);          // defensive copy
    }
    public String getName() { return name; }
    public List<String> getSubjects() {
        return Collections.unmodifiableList(subjects);      // no leaking of internals
    }
}
```

### Q27. Can you name some immutable classes available in Java?
**A:** `String`, wrapper classes (`Integer`, `Long`, `Double`, `Boolean`, ...), `LocalDate`/`LocalDateTime`, `BigDecimal`/`BigInteger`, `UUID`, and records (by design for their state components).

### Q28. Why is String considered immutable?
**A:** Once created, a String's value cannot change. Every operation (concat, replace, etc.) creates a new String object. Benefits:
- **Security** (class names, DB URLs, file paths)
- **String pool caching** and memory savings
- **Hashcode caching** (good for HashMap keys)
- **Thread safety**

### Q29. Explain the output: `String str = "harsh"; str = "aditya"; System.out.println(str);`
**A:** Output is **`aditya`**. The reference `str` now points to a different String object, and the original `"harsh"` object is not modified (it stays in the pool until garbage-collected, if eligible).

### Q30. Do you still think String is immutable if the reference is reassigned?
**A:** Yes. Reassignment changes the **reference**, not the **object**.

```java
String s1 = "harsh";
String s2 = s1;
s1 = "aditya";
System.out.println(s2); // harsh  (original object unchanged)
```

### Q31. What is the difference between String literal and `new String("value")`?
**A:**
- A **literal** uses the String Constant Pool, so the same value is reused.
- `new String("value")` always creates a **new heap object**, and the literal may also exist in the pool.

```java
String a = "java";
String b = "java";
String c = new String("java");
System.out.println(a == b);       // true
System.out.println(a == c);       // false
System.out.println(a.equals(c));  // true
```

### Q32. How many objects are created with `new String("Sumanth")`?
**A:** Usually **one new heap object**, plus **one pooled literal** if `"Sumanth"` is not already in the pool (so 1 or 2 objects).

### Q33. What is the scope of Heap memory and String Constant Pool?
**A:** The **heap** stores all objects and is shared across threads, with a lifetime managed by GC. The **String pool** stores interned string literals and, in modern JVMs (Java 7+), lives inside the heap and is managed by the JVM.

### Q34. What is the difference between List and Set?
**A:** `List` allows duplicates and preserves positional (index-based) order. `Set` does not allow duplicates.

```java
List<Integer> list = new ArrayList<>(List.of(1, 2, 2, 3)); // [1, 2, 2, 3]
Set<Integer> set   = new HashSet<>(List.of(1, 2, 2, 3));   // [1, 2, 3]
```

### Q35. Which collection preserves insertion order?
**A:** `List` implementations (`ArrayList`, `LinkedList`) and, among Sets, `LinkedHashSet` (also `LinkedHashMap` for maps).

### Q36. Which Set implementation keeps elements sorted?
**A:** `TreeSet`, sorted by natural ordering or a `Comparator`.

```java
Set<String> names = new TreeSet<>(Comparator.reverseOrder());
```

### Q37. What is the difference between HashSet, LinkedHashSet, and TreeSet?
**A:**

| Feature | HashSet | LinkedHashSet | TreeSet |
|---|---|---|---|
| Order | No guaranteed order | Insertion order | Sorted order |
| Backed by | HashMap | HashMap + linked list | Red-Black tree |
| Performance | O(1) | O(1) | O(log n) |
| Null allowed | One null | One null | Not allowed (natural ordering) |

### Q38. What is ConcurrentHashMap?
**A:** A thread-safe `Map` optimized for concurrent access without locking the entire map. It uses CAS and fine-grained locking on bins/buckets, so reads are mostly lock-free. It does not allow `null` keys or values.

```java
Map<String, Integer> map = new ConcurrentHashMap<>();
map.put("a", 1);
map.merge("a", 1, Integer::sum);      // atomic
map.computeIfAbsent("b", k -> 10);    // atomic
```

### Q39. When would you use CopyOnWriteArrayList?
**A:** When reads are frequent and writes are rare (e.g., listener lists, config lists). Every write copies the underlying array, and iterators work on a snapshot, so they never throw `ConcurrentModificationException`.

### Q40. If two threads need to modify/write data in a list, which collection can be used?
**A:**
- Read-heavy: `CopyOnWriteArrayList`.
- General: `Collections.synchronizedList(new ArrayList<>())` (manually synchronize during iteration).
- Write-heavy / producer-consumer: `ConcurrentLinkedQueue` / `BlockingQueue` or proper locking.

```java
List<String> list = Collections.synchronizedList(new ArrayList<>());
```

### Q41. What are alternative ways to safely modify a collection while iterating?
**A:** Modifying a collection in an enhanced `for` loop throws `ConcurrentModificationException` (fail-fast). Safe options:

```java
// 1. Iterator.remove()
Iterator<Integer> it = list.iterator();
while (it.hasNext()) {
    if (it.next() % 2 == 0) it.remove();
}

// 2. removeIf (Java 8+)
list.removeIf(n -> n % 2 == 0);

// 3. Collect changes separately
List<Integer> toRemove = new ArrayList<>();
for (Integer n : list) if (n % 2 == 0) toRemove.add(n);
list.removeAll(toRemove);

// 4. Concurrent collection
List<Integer> safe = new CopyOnWriteArrayList<>(list);
```

### Q42. What is the difference between Vector and ArrayList?
**A:** `Vector` is synchronized and legacy. `ArrayList` is not synchronized and is generally preferred (use external synchronization or `CopyOnWriteArrayList` when needed). `Vector` also grows by doubling, while `ArrayList` grows by ~50%.

---

# 3. Spring Boot

### Q43. What is the difference between Spring and Spring Boot?
**A:** Spring needs more manual configuration (XML/Java config, server setup). Spring Boot adds **auto-configuration, starter dependencies, an embedded server, and faster setup**, so you can run an application with minimal configuration.

### Q44. What are Starter Dependencies in Spring Boot?
**A:** Curated dependency bundles for common features, so you don't manage individual library versions.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<!-- others: spring-boot-starter-data-jpa, -security, -test -->
```

### Q45. What is Auto Configuration?
**A:** Spring Boot automatically configures beans based on the **classpath**, **properties**, and **existing beans**. For example, if `spring-boot-starter-data-jpa` and an H2 driver are on the classpath, it configures a `DataSource` and `EntityManagerFactory`. You can override it by defining your own beans or using `exclude`.

### Q46. What are the advantages of an embedded server?
**A:** The app runs as a standalone JAR (`java -jar app.jar`) with Tomcat/Jetty/Undertow embedded. No external server setup or WAR deployment is needed for common use cases, which makes it simple for containers and microservices.

### Q47. What are the commonly used Spring Boot annotations?
**A:** `@SpringBootApplication`, `@RestController`, `@Service`, `@Repository`, `@Component`, `@Autowired` / `@RequiredArgsConstructor` (Lombok), `@Configuration`, `@Bean`, `@RequestMapping`, `@GetMapping`.

```java
@RestController
@RequestMapping("/users")
@RequiredArgsConstructor
public class UserController {
    private final UserService userService;

    @GetMapping("/{id}")
    public UserResponse get(@PathVariable Long id) {
        return userService.findById(id);
    }
}
```

### Q48. What is the purpose of `@SpringBootApplication`?
**A:** It is a meta-annotation that combines:
- `@SpringBootConfiguration` (a `@Configuration` class)
- `@EnableAutoConfiguration`
- `@ComponentScan`

```java
@SpringBootApplication
public class App {
    public static void main(String[] args) {
        SpringApplication.run(App.class, args);
    }
}
```

### Q49. When does Spring Boot start and what happens internally?
**A:** The `main` method calls `SpringApplication.run()`, which:
1. Creates the application context.
2. Scans components (`@ComponentScan`).
3. Applies auto-configuration.
4. Creates beans and performs dependency injection.
5. Starts the embedded server (for web apps).

### Q50. Which versions of Spring Boot and Spring Framework have you worked on?
**A:** Mention your real versions. Key point: **Spring Boot 3.x uses Spring Framework 6 and requires Java 17+** (also the `javax.*` → `jakarta.*` namespace change). Spring Boot 2.x uses Spring 5 and Java 8+.

### Q51. What is DispatcherServlet and when is it used?
**A:** It is the **front controller** in Spring MVC. It receives all HTTP requests in web applications and routes them to the right handlers (controllers) using handler mappings, then resolves the response (view or JSON via message converters).

### Q52. Is DispatcherServlet used in non-web Spring Boot applications?
**A:** No, it is specific to Spring MVC/web applications. Console, batch, or messaging apps don't use it.

### Q53. What is the difference between `@RestController` and `@Controller`?
**A:** `@RestController` = `@Controller` + `@ResponseBody`, so it returns the response body (JSON/XML) directly. `@Controller` usually returns view names unless `@ResponseBody` is used.

```java
@Controller
public class PageController {
    @GetMapping("/home") public String home() { return "home"; }               // view name
    @GetMapping("/data") @ResponseBody public String data() { return "hi"; }   // body
}

@RestController
public class ApiController {
    @GetMapping("/api/data") public String data() { return "hi"; }             // body
}
```

### Q54. What is the difference between `@RequestMapping`, `@GetMapping`, and `@PutMapping`?
**A:** `@RequestMapping` is the generic mapping (any HTTP method via `method=`). `@GetMapping` and `@PutMapping` are shortcuts for GET and PUT HTTP methods.

```java
@RequestMapping(value = "/users", method = RequestMethod.GET)
@GetMapping("/users")                 // same as above
@PutMapping("/users/{id}")            // PUT shortcut
```

### Q55. How does Dependency Injection work in Spring?
**A:** The Spring (IoC) container creates beans and wires their dependencies through **constructor, setter, or field injection**. Constructor injection is generally preferred (immutability, easier testing, required dependencies).

```java
@Service
public class OrderService {
    private final PaymentService paymentService;

    public OrderService(PaymentService paymentService) { // constructor injection
        this.paymentService = paymentService;
    }
}
```

### Q56. What is the default scope of a Spring Bean?
**A:** **Singleton.**

### Q57. What is a Singleton Bean?
**A:** A bean with **one instance per Spring application context** (not per JVM). All injections of that bean share the same instance.

### Q58. Is a Singleton Bean shared across multiple threads?
**A:** Yes, the same singleton instance can be accessed by multiple threads.

### Q59. Are Singleton Beans thread-safe by default?
**A:** No. Thread-safety depends on the bean's design. **Stateless** beans are safe; beans with mutable shared state need synchronization or thread-safe structures.

```java
@Service
public class CounterService {
    private int count = 0;                      // NOT thread-safe
    private final AtomicInteger safe = new AtomicInteger();  // thread-safe
}
```

### Q60. Can multiple bean instances be created in Spring?
**A:** Yes: with **prototype scope**, with multiple bean definitions of the same class, or by creating objects manually with `new` (outside the container).

```java
@Component
@Scope("prototype")
public class ReportGenerator {}
```

### Q61. What is the difference between `@Component`, `@Service`, and `@Repository`?
**A:**
- `@Component`: generic stereotype for any Spring-managed bean.
- `@Service`: business layer (semantic marker).
- `@Repository`: persistence layer, with automatic **exception translation** support.

### Q62. Why do we use `@Service` instead of `@Component`?
**A:** Both register beans. `@Service` communicates the business-layer responsibility, improves readability, and allows layer-specific AOP/pointcuts.

### Q63. Can `@Component` be used in place of `@Service`?
**A:** Yes, it will work as a bean, but `@Service` is preferred for semantic clarity.

### Q64. Can `@Repository` be replaced with `@Component`?
**A:** It may still be detected as a bean, but repository-specific **exception translation** can be lost.

### Q65. What is Exception Translation in Spring?
**A:** Spring converts persistence-specific exceptions (e.g., `SQLException`, Hibernate exceptions) into Spring's unchecked `DataAccessException` hierarchy (via `PersistenceExceptionTranslationPostProcessor` for `@Repository` beans). This keeps the service layer independent of the persistence technology.

---

# 4. REST API

### Q66. What is the difference between PUT and POST?
**A:**
- **PUT** updates/replaces a known resource (`PUT /users/10`) and is **idempotent**.
- **POST** creates/submits/processes data (`POST /users`) and is **not necessarily idempotent**.

```java
@PostMapping("/users")
public ResponseEntity<User> create(@RequestBody User u) { ... }   // creates new

@PutMapping("/users/{id}")
public ResponseEntity<User> update(@PathVariable Long id, @RequestBody User u) { ... } // replaces
```

### Q67. Can POST be used instead of PUT for updating a resource? Why or why not?
**A:** Technically possible, but PUT is preferred for an idempotent full update of a known resource: repeating the same PUT gives the same result. POST may be used for non-idempotent operations or action endpoints (e.g., `POST /orders/10/cancel`).

---

# 5. Testing

### Q68. How do you test your applications?
**A:** Mention unit tests (JUnit + Mockito), integration tests (`@SpringBootTest`, Testcontainers), API tests (MockMvc / REST Assured), test profiles, code coverage (JaCoCo), and CI pipelines (Jenkins/GitHub Actions) if applicable.

### Q69. What is JUnit?
**A:** A unit testing framework for Java (JUnit 5 = Jupiter) used to write and run repeatable automated tests.

### Q70. What are the commonly used JUnit annotations?
**A:** `@Test`, `@BeforeEach`, `@AfterEach`, `@BeforeAll`, `@AfterAll`, `@DisplayName`, `@ParameterizedTest`, `@Disabled`.

```java
class CalculatorTest {
    Calculator calc;

    @BeforeEach void setUp() { calc = new Calculator(); }

    @Test
    @DisplayName("Adds two numbers")
    void add() { assertEquals(5, calc.add(2, 3)); }

    @ParameterizedTest
    @ValueSource(ints = {2, 4, 6})
    void isEven(int n) { assertTrue(n % 2 == 0); }
}
```

### Q71. What is Mockito and when do you use it?
**A:** A mocking framework used to mock dependencies and isolate the unit under test (e.g., mock a repository when testing a service).

```java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {
    @Mock UserRepository repo;
    @InjectMocks UserService service;

    @Test
    void findUser() {
        when(repo.findById(1L)).thenReturn(Optional.of(new User(1L, "Ravi")));
        assertEquals("Ravi", service.findById(1L).name());
        verify(repo).findById(1L);
    }
}
```

### Q72. What is the difference between unit testing and integration testing in Spring Boot?
**A:** **Unit tests** isolate logic (dependencies mocked, no Spring context, fast). **Integration tests** load the Spring context or real components (DB, web layer) to validate wiring and behavior (`@SpringBootTest`, `@DataJpaTest`, `@WebMvcTest`).

---

# 6. Coding Exercises (Streams)

### Q73. Given `var word = "Pneumonoultramicroscopicsilicovolcanoconiosis";` count the number of characters using Streams.
**A:** Use `word.chars().count()`. Clarify characters vs words.

```java
var word = "Pneumonoultramicroscopicsilicovolcanoconiosis";
long count = word.chars().count();
System.out.println(count); // 45
```

### Q74. Sort the characters of the given word in ascending order using Streams.
**A:**
```java
String sorted = word.chars()
        .sorted()
        .mapToObj(c -> String.valueOf((char) c))
        .collect(Collectors.joining());
```

### Q75. Given `int[] intArr = {1, 23, 6, 4, 11, 8, 9, 11, 23, 6, 7, 4};` find the sum of all odd numbers using Streams.
**A:**
```java
int sum = Arrays.stream(intArr)
        .filter(n -> n % 2 != 0)
        .sum();
// 1 + 23 + 11 + 9 + 11 + 23 + 7 = 85
```

### Q76. Given `int number = 12345;` find the sum of the digits using Streams.
**A:**
```java
int sum = String.valueOf(number)
        .chars()
        .map(c -> c - '0')
        .sum();
// 15
```

### Q77. Explain `String.valueOf(number).chars()` step by step.
**A:**
1. `String.valueOf(12345)` converts the number to the text `"12345"`.
2. `.chars()` returns an `IntStream` of the characters' Unicode code units: `49, 50, 51, 52, 53`.
3. `.map(c -> c - '0')` converts each code to its digit value: `1, 2, 3, 4, 5`.
4. `.sum()` adds them up: `15`.

### Q78. Why do we subtract `'0'` while converting character digits to integers?
**A:** Digit characters have consecutive code values (`'0'` = 48, `'1'` = 49, ...). So `'1' - '0'` = `49 - 48` = `1`. Without subtracting, you'd get the character code (49), not the digit.

### Q79. Print all two-digit numbers from the given int array and return the result as a List.
**A:**
```java
List<Integer> twoDigits = Arrays.stream(intArr)
        .filter(n -> Math.abs(n) >= 10 && Math.abs(n) <= 99)
        .boxed()
        .toList();
// [23, 11, 11, 23]
```

### Q80. Why use `distinct()` when collecting two-digit values into a List?
**A:** `distinct()` removes duplicates while still letting you return the output as a `List`.

```java
List<Integer> unique = Arrays.stream(intArr)
        .filter(n -> Math.abs(n) >= 10 && Math.abs(n) <= 99)
        .boxed()
        .distinct()
        .toList();
// [23, 11]
```

### Q81. Why use `Collectors.toSet()` instead of `distinct().toList()`?
**A:** `toSet()` gives unique values as a `Set`, with no guaranteed order (depending on implementation). `distinct().toList()` produces a `List` of unique values while preserving encounter order. Choose by the expected output type.

```java
Set<Integer> set  = Arrays.stream(intArr).boxed().collect(Collectors.toSet());
List<Integer> lst = Arrays.stream(intArr).boxed().distinct().toList();
```

---

# 7. Interfaces & Default Methods

### Q82. What are default methods in Java interfaces?
**A:** Methods with an implementation inside an interface, declared with the `default` keyword (Java 8).

```java
interface A {
    default void display() {
        System.out.println("Default display from A");
    }
}
```

### Q83. Why were default methods introduced in Java 8?
**A:** To add new methods to interfaces **without breaking existing implementations** (backward compatibility), e.g., `List.forEach()`, `Collection.stream()`.

### Q84. What happens when two interfaces contain the same default method and a class implements both?
**A:** A **compilation error**, unless the class overrides the method and resolves the ambiguity.

### Q85. What will happen if class X implements interfaces A and B, both having default `display()`?
**A:** Compilation error due to duplicate default method ambiguity ("class X inherits unrelated defaults for display()").

```java
interface A { default void display() { System.out.println("A"); } }
interface B { default void display() { System.out.println("B"); } }

class X implements A, B { }   // ❌ compile error
```

### Q86. How do you resolve ambiguity caused by multiple default methods?
**A:** Override the method in class X and either call one of the interface versions (`A.super.display()` / `B.super.display()`) or provide custom logic.

```java
class X implements A, B {
    @Override
    public void display() {
        A.super.display();   // or B.super.display(), or custom logic
    }
}
```

### Q87. Explain the purpose of `@Override public void display(){ A.super.display(); }`
**A:** The class overrides the ambiguous method and explicitly delegates to interface A's default implementation, which resolves the conflict.

### Q88. What is the difference between `super.display()` and `A.super.display()`?
**A:** `super.display()` calls the **superclass** method. `A.super.display()` calls the **default method of interface A**.

### Q89. Can we call an interface default method using `InterfaceName.super.method()`?
**A:** Yes, but only from an implementing class's instance method, usually inside an override.

### Q90. What is the output of `A a1 = new X(); a1.display();` after X overrides `display()` and calls `A.super.display()`? Which method gets executed at runtime and why?
**A:** It invokes `X.display()`, which delegates to `A.super.display()`, so the output is from A's default display method. This is **runtime polymorphism (dynamic dispatch)**: the actual object type (X) decides which method runs.

```java
interface A { default void display() { System.out.println("A display"); } }
interface B { default void display() { System.out.println("B display"); } }

class X implements A, B {
    @Override
    public void display() {
        A.super.display();
    }
}

public class Main {
    public static void main(String[] args) {
        A a1 = new X();
        a1.display();   // Output: A display
    }
}
```

### Q91. Which method gets executed at runtime and why?
**A:** `X.display()` runs because the **object type (X)** determines runtime method dispatch. The reference type (A) only restricts which methods are accessible at compile time.

### Q92. What is the reference type and object type in `A a1 = new X();`?
**A:** Reference type is **A**; object (runtime) type is **X**.
