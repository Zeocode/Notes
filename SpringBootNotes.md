# Spring – Bean, IOC, DI, AOP & Web Notes

---

## @Bean

- Tells Spring container to create and manage the Java object.
- Other Java objects **cannot** be seen by Spring unless annotated with `@Bean`.

### ProjectConfig.java

```java
@Configuration
@ComponentScan
class ProjectConfig {

    @Bean
    methodName() { }
}
```

### Application.java

```java
main() {
    // container = new AnnotationConfigApplicationContext(ProjectConfig.class);
    container.getBean("methodName", Vehicle.class);
}
```

---

## Spring IOC Container

> Manages objects, modules, and dependencies. Reduces manual object creation.

### Responsibilities

- Instantiate the application class
- Configure the application
- Assemble dependencies (wiring objects)

### Types of IOC

| Type | Description |
|------|-------------|
| `BeanFactory` | Basic container |
| `ApplicationContext` | Advanced container (most common) |

### Benefits of IOC

- Decoupling
- Less code
- Unit testing
- Reusability
- Independent development
- Easily replace modules

---

## NoUniqueBeanDefinitionException

Occurs when the container finds **more than one bean of the same type**.

```java
container.getBean(Vehicle.class); // has 3 beans → exception
```

---

## Different Ways to Name a Bean

### 1. Method Name (default)

Bean name defaults to the method name.

### 2. Using `@Bean` Annotation

```java
@Bean(name = "x")
@Bean(value = "x")
@Bean("x")
```

### 3. Multiple Beans of Same Class

```java
@Bean
vehicle1() { return new Vehicle(); }

@Bean
vehicle2() { return new Vehicle(); }

@Bean
vehicle3() { return new Vehicle(); }
```

---

## @Primary Annotation

Used when multiple beans of the same type exist — marks one as the default choice.

---

## @Bean vs @Component vs @Repository / @Service / @Controller

| Feature | `@Bean` | `@Component` |
|--------|---------|-------------|
| Instances | Multiple | Only one |
| Usage | Java config class | After component scan |
| Code | More code | Less code |
| Control | Full control | Less control |

> `@Repository`, `@Service`, `@Controller` are **stereotypes** of `@Component` used for specific
> layers.

---

## @PostConstruct & @PreDestroy

- `@PostConstruct` – Runs **after** bean construction
- `@PreDestroy` – Used for cleanup/initialization logic before destruction

---

## Add Bean Programmatically

```java
Supplier<Vehicle> volkswagenSupplier = () -> new Volkswagen();
context.registerBean(
    "volkswagen",
    Vehicle.class,
    volkswagenSupplier
);
```

---

## Bean with XML Configuration

```xml
<bean id="x" class="com.newXmlObject" />
```

```java
new ClassPathXmlApplicationContext("...");
context.close();
```

---

## Spring Wiring / Autowiring

Spring does **not** wire on its own. We wire via:

### 1. Method Call / Method Parameter

```java
@Bean
// Constructor injection (works with @Bean)
```

### 2. @Autowired

Simple change → more professional. Works with `@Bean`, `@Component` classes.

```java
@Autowired(required = false) // optional dependency
```

---

## Three Ways of Autowiring

| Method | Recommended? | Notes |
|--------|-------------|-------|
| Field injection | ❌ Not recommended | Can't use `final` fields |
| Setter injection | ⚠️ Not for PROD | Can't make field `final` |
| Constructor injection | ✅ Preferred | Supports `final`, most secure |

---

## Autowiring Multiple Beans

When multiple beans of same type exist, resolution order:

1. **Method name** – Container picks bean matching parameter name
2. **@Primary** – One bean marked primary is chosen by default
3. **@Qualifier** – Specify exact bean

```java
@Qualifier("name")
@Bean(name = "x")
@Component(value = "y")
constructor(@Qualifier("z") Vehicle v)
```

---

## Circular Dependency

```
Person ↔ Vehicle
```

Indicates a **cyclic dependency** issue — avoid or use `@Lazy`.

---

## @ComponentScan

```java
@ComponentScan(basePackages = "com.example")
@ComponentScan(basePackageClasses = MyClass.class)
```

Scans the base package and automatically detects Spring beans.

---

## getBeanNamesForType

```java
context.getBeanNamesForType(Person.class);
```

Returns all bean names of type `Person`. Useful when multiple beans exist.

---

## Bean Scopes

| Scope | Annotation | Description |
|-------|-----------|-------------|
| Singleton | `@Scope(BeanDefinition.SCOPE_SINGLETON)` | One instance (default) |
| Prototype | `@Scope(BeanDefinition.SCOPE_PROTOTYPE)` | New instance every time |
| Request | `@RequestScope` | Web – per HTTP request |
| Session | `@SessionScope` | Web – per HTTP session |
| Application | `@ApplicationScope` | Web – per app lifecycle |

### Eager vs Lazy

- **Default → Eager** (created at startup)
- **`@Lazy` → Lazy** (not created until first use)

---

## Singleton vs Prototype

| Feature | Singleton | Prototype |
|---------|-----------|-----------|
| Instances | One | New per request |
| Created | At startup | On demand |
| Mutability | Immutable (preferred) | Mutable |
| Usage | Pure logic, common | Mutable / multi-thread |

---

## Web Bean Scopes (HTTP Lifecycle)

### 1. @RequestScope

- New bean per HTTP request
- Destroyed after request completes
- Avoids storing unnecessary data

### 2. @SessionScope

- Lives for entire user session
- Persists across page refreshes
- Ideal for user-specific state
- ⚠️ Avoid storing too much (memory impact)

### 3. @ApplicationScope

- Lives for entire application lifetime
- Shared across **all users**
- Similar to Singleton but web-specific
- Good for config, counters, constants
- ⚠️ Never store per-user data here

---

## AOP (Aspect-Oriented Programming)

### Purpose

Used for **cross-cutting concerns**:
- Transaction management
- Logging
- Security
- Auditing

### Spring AOP

- Dynamically uses **proxies** (pluggable)
- Non-intrusive — doesn't modify original code

---

## Key AOP Terminology

| Term | Description |
|------|-------------|
| **Joinpoint** | Method inside the target object |
| **Target Object** | Actual object being advised (e.g., VehicleService bean) |
| **Pointcut** | Expression matching method execution |
| **Advice** | When to act — before/after/around |
| **Aspect** | The logic executed (before/after/around) |
| **Weaving** | Linking aspects with business logic |

> A **proxy object** is given which controls actual method invocation.

---

## Types of Advice

| Annotation | Description |
|------------|-------------|
| `@Before` | Runs before method |
| `@After` | Runs after method (always) |
| `@AfterReturning` | Runs after successful return |
| `@AfterThrowing` | Runs after exception |
| `@Around` | Wraps method (before + after) |

---

## Configuring AOP

```java
@Configuration
@EnableAspectJAutoProxy
class ProjectConfig { }
```

```java
@Aspect
@Component
public class LoggerAspect {

    @Around("execution(* com.example.services.*.*(..))")
    public void log(ProceedingJoinPoint joinPoint) throws Throwable {
        // Log info here
        joinPoint.proceed();
    }
}
```

### Ordering Advices

```java
@Order(1) // Controls priority when multiple advices apply
```

---

## Web Apps

### Before Spring (Servlets)

- One servlet per URL

### After Spring (DispatcherServlet)

- Single servlet for all URLs — `DispatcherServlet`

### Approaches

| Approach | Description |
|----------|-------------|
| Spring MVC (JSP) | With view/UI |
| Spring Boot | No view/UI (REST APIs) |

---

## Spring Boot Features

### Before Spring Boot (Traditional Spring)

- Configure manually (Maven/Gradle)
- Understand servlet internals
- Package WAR, deploy manually
- Manual application monitoring

### After Spring Boot

- Automatic configuration
- Embedded web server
- Production-ready features (Actuator, metrics, monitoring)

---

## @SpringBootApplication

```java
@SpringBootApplication
// Includes:
// @Configuration
// @EnableAutoConfiguration
// @ComponentScan
```

---

## Spring Boot Autoconfiguration

Enable debug output in `application.properties`:
```properties
debug=true
```

| Match Type | Description |
|-----------|-------------|
| Positive match | Dependency in `pom.xml` → bean autoconfigured |
| Negative match | No dependency OR custom bean defined → not autoconfigured |
| Exclusion | `@EnableAutoConfiguration(exclude = ...)` |
| Unconditional | Always configured regardless of dependencies |

---

## Default Port & Context Path

```properties
server.port=8080       # default
server.port=0          # random port (useful for testing)
```

---

## Lombok

| Annotation | Generates |
|-----------|-----------|
| `@Data` | Getters, Setters, Equals, HashCode, ToString |
| `@Slf4j` | Logger instance automatically |

---

## @RequestParam vs @PathVariable

| Annotation | Usage |
|-----------|-------|
| `@RequestParam` | Query parameters — filter/page params (`?key=value`) |
| `@PathVariable` | Path parameters (`/users/{id}`) |

---

## Validation

```java
@Valid       // validates request body
@Validated   // validates method params
```

- Used to secure and validate API input
- Prevents unwanted/malformed data
- Supports **custom annotations** for custom validation logic

Integrate by annotating entity fields with constraints, then adding `@Valid` to the request body
in the controller.
A failed check returns a 400 response before the handler runs.

```java
@Entity
public class Contact {
    @Id
    @GeneratedValue
    private Long id;

    @NotBlank(message = "Name is required")
    private String name;

    @Email(message = "Email must be valid")
    private String email;
}

@RestController
@RequestMapping("/contacts")
public class ContactController {

    @PostMapping
    public ResponseEntity<Contact> create(@Valid @RequestBody Contact contact) {
        return ResponseEntity.status(HttpStatus.CREATED).body(contactRepository.save(contact));
    }
}
```

Use `@Validated` on the class (not on the entity) to validate method parameters such as
`@RequestParam` or `@PathVariable` constraints.

When `@Valid` fails, Spring throws `MethodArgumentNotValidException`.
Handle it in a `@ControllerAdvice` to return the field errors as a readable 400 response:

```java
@RestControllerAdvice
public class ValidationExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<Map<String, String>> handleValidation(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new LinkedHashMap<>();
        for (FieldError error : ex.getBindingResult().getFieldErrors()) {
            errors.put(error.getField(), error.getDefaultMessage());
        }
        return ResponseEntity.badRequest().body(errors);
    }
}
```

For a request with a blank name and invalid email, the response body is
`{"name":"Name is required","email":"Email must be valid"}`.
Violations from `@Validated` method parameters throw `ConstraintViolationException` instead,
which can be handled the same way.

Alternatively, handle the errors inside the controller by declaring an `Errors` (or
`BindingResult`) parameter
directly after the `@Valid` argument. Spring then passes the failures to the method instead of
throwing `MethodArgumentNotValidException`:

```java
@PostMapping
public ResponseEntity<?> create(@Valid @RequestBody Contact contact, Errors errors) {
    if (errors.hasErrors()) {
        Map<String, String> fieldErrors = new LinkedHashMap<>();
        errors.getFieldErrors().forEach(e -> fieldErrors.put(e.getField(), e.getDefaultMessage()));
        return ResponseEntity.badRequest().body(fieldErrors);
    }
    return ResponseEntity.status(HttpStatus.CREATED).body(contactRepository.save(contact));
}
```

`Errors` must immediately follow the `@Valid` argument; otherwise Spring throws the exception and
the `@ControllerAdvice` handles it.

### @Validated for method and parameter validation

`@Validated` has three placements:

- **On a class:** enables method-level validation for the bean, so constraints on method parameters
  (such as `@RequestParam` or `@PathVariable`) are checked. Spring Boot registers the required
  post-processor when the validation starter is present.
- **On a method:** applies the same method-level validation to that method only.
- **On a parameter:** validates that argument, like `@Valid`, and selects validation groups.

```java
@RestController
@RequestMapping("/contacts")
@Validated
public class ContactController {

    @GetMapping("/{id}")
    public Contact getById(@PathVariable @Min(1) long id) {
        return contactRepository.findById(id).orElseThrow();
    }

    @GetMapping
    public List<Contact> search(@RequestParam @Size(min = 2, max = 20) String name) {
        return contactRepository.findByName(name);
    }

    @PostMapping
    public Contact create(@Validated(OnCreate.class) @RequestBody Contact contact) {
        return contactRepository.save(contact);
    }
}
```

Violations of parameter constraints throw `ConstraintViolationException`, which the
`@ControllerAdvice` above can handle.
Use `@Valid` for ordinary bean validation and `@Validated` when you need method-level checks or
validation groups.

`OnCreate` is a marker interface used to group constraints.
Each constraint can belong to one or more groups, so the same entity can be validated differently
for create and update:

```java
public interface OnCreate {}
public interface OnUpdate {}

@Entity
public class Contact {
    @Id
    @NotNull(groups = OnUpdate.class)          // id is required only on update
    private Long id;

    @NotBlank(groups = {OnCreate.class, OnUpdate.class})
    private String name;

    @Email(groups = {OnCreate.class, OnUpdate.class})
    private String email;
}

@RestController
@RequestMapping("/contacts")
@Validated
public class ContactController {

    @PostMapping
    public Contact create(@Validated(OnCreate.class) @RequestBody Contact contact) {
        return contactRepository.save(contact);   // id is ignored here, not validated
    }

    @PutMapping("/{id}")
    public Contact update(@Validated(OnUpdate.class) @RequestBody Contact contact) {
        return contactRepository.save(contact);   // id must be present
    }
}
```

When groups are specified, only constraints in those groups are checked.
A constraint with no `groups` belongs to `Default`, which is not checked when `OnCreate` or
`OnUpdate` is passed,
so put every constraint in a group you validate.

---

## @ControllerAdvice

A global `@Component` that:

- Handles **global exceptions** across all controllers
- Shares common logic across multiple controllers
- Contains methods annotated with `@ExceptionHandler`

### @ExceptionHandler

- Intercepts and resolves exceptions at the global level
- Can handle **multiple exception types**
- Applies to web-layer (controller) exceptions

```java
@ControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(Exception.class)
    public ResponseEntity<String> handleException(Exception ex) {
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                             .body(ex.getMessage());
    }
}
```

---

## RestTemplate & FeignClient

Used for making HTTP calls to external services / microservices.

| Tool | Description |
|------|-------------|
| `RestTemplate` | Traditional HTTP client (synchronous) |
| `FeignClient` | Declarative HTTP client (annotation-based) |

### RestTemplate

Synchronous HTTP client used to make REST API calls to external services or microservices.

```java
@Service
public class PaymentService {

    private final RestTemplate restTemplate;

    public PaymentService(RestTemplate restTemplate) {
        this.restTemplate = restTemplate;
    }

    public String getPaymentStatus(int paymentId) {
        String url = "https://api.example.com/payments/" + paymentId;
        ResponseEntity<String> response = restTemplate.getForEntity(url, String.class);
        return response.getBody();
    }

    public Payment createPayment(Payment payment) {
        String url = "https://api.example.com/payments";
        ResponseEntity<Payment> response = restTemplate.postForEntity(url, payment, Payment.class);
        return response.getBody();
    }
}
```

> ⚙️ Register `RestTemplate` as a bean in your config:
```java
@Bean
public RestTemplate restTemplate() {
    return new RestTemplate();
}
```

---

### FeignClient

Declarative HTTP client — define an interface with annotations and Spring generates the implementation automatically.

| Feature | RestTemplate | FeignClient |
|---------|-------------|------------|
| Style | Imperative | Declarative |
| Code | More boilerplate | Less code |
| Integration | Standard Spring | Spring Cloud |

**1️⃣ Add the dependency (`build.gradle`):**

```groovy
implementation 'org.springframework.cloud:spring-cloud-starter-openfeign'
```

**2️⃣ Enable Feign in your main/config class:**

```java
@SpringBootApplication
@EnableFeignClients
public class ExpenseManagerApplication { }
```

**3️⃣ Define the Feign client interface:**

```java
@FeignClient(name = "payment-service", url = "https://api.example.com")
public interface PaymentClient {

    @GetMapping("/payments/{id}")
    String getPaymentStatus(@PathVariable("id") int paymentId);

    @PostMapping("/payments")
    Payment createPayment(@RequestBody Payment payment);
}
```

**4️⃣ Inject and use it like any other Spring bean:**

```java
@Service
public class PaymentService {

    private final PaymentClient paymentClient;

    public PaymentService(PaymentClient paymentClient) {
        this.paymentClient = paymentClient;
    }

    public String getStatus(int id) {
        return paymentClient.getPaymentStatus(id);
    }
}
```

> 💡 No HTTP boilerplate needed — Spring generates the implementation at runtime.


---

## @Profile

Used to register beans **conditionally** based on the active environment (e.g., `dev`, `prod`,
`test`).
Spring only creates the bean if the specified profile is currently active.

---

### 1️⃣ Define Profile-Specific Beans

```java
// Runs only in "dev" profile — uses a fake/mock payment gateway
@Component
@Profile("dev")
public class MockPaymentService implements PaymentService {

    @Override
    public String processPayment(double amount) {
        return "DEV: Simulated payment of $" + amount;
    }
}
```

```java
// Runs only in "prod" profile — uses the real payment gateway
@Component
@Profile("prod")
public class StripePaymentService implements PaymentService {

    @Override
    public String processPayment(double amount) {
        // Real Stripe API call here
        return "PROD: Payment of $" + amount + " processed via Stripe";
    }
}
```

---

### 2️⃣ Activate a Profile in `application.properties`

```properties
# application.properties
spring.profiles.active=dev
```

Or use **profile-specific property files**:

```
application.properties          ← shared config
application-dev.properties      ← loaded when profile = dev
application-prod.properties     ← loaded when profile = prod
```

```properties
# application-dev.properties
server.port=8080
db.url=jdbc:h2:mem:devdb

# application-prod.properties
server.port=443
db.url=jdbc:postgresql://prod-server/expensedb
```

---

### 3️⃣ @Profile on a @Configuration Class

```java
@Configuration
@Profile("dev")
public class DevDataSourceConfig {

    @Bean
    public DataSource dataSource() {
        // In-memory H2 database for development
        return new EmbeddedDatabaseBuilder()
                .setType(EmbeddedDatabaseType.H2)
                .build();
    }
}
```

```java
@Configuration
@Profile("prod")
public class ProdDataSourceConfig {

    @Bean
    public DataSource dataSource() {
        HikariDataSource ds = new HikariDataSource();
        ds.setJdbcUrl("jdbc:postgresql://prod-server/expensedb");
        ds.setUsername("prod_user");
        ds.setPassword("secret");
        return ds;
    }
}
```

---

### 4️⃣ Activate Profile in Tests with `@ActiveProfiles`

```java
@SpringBootTest
@ActiveProfiles("dev")          // forces the dev profile during this test
class PaymentServiceTest {

    @Autowired
    PaymentService paymentService;  // injects MockPaymentService

    @Test
    void testMockPayment() {
        String result = paymentService.processPayment(100.0);
        assertEquals("DEV: Simulated payment of $100.0", result);
    }
}
```

---

### 5️⃣ Multiple Profiles on One Bean

```java
@Component
@Profile({"dev", "test"})   // active in BOTH dev and test environments
public class SeedDataLoader implements CommandLineRunner {

    @Override
    public void run(String... args) {
        System.out.println("Loading seed data for dev/test...");
    }
}
```

---

### 🔑 Key Points

| Feature | Detail |
|---------|--------|
| `@Profile("dev")` | Bean only created when `dev` profile is active |
| `spring.profiles.active` | Set active profile in `application.properties` |
| `application-{profile}.properties` | Profile-specific config files |
| `@ActiveProfiles` | Use in tests to set the active profile |
| Multiple profiles | `@Profile({"dev", "test"})` |
| Default profile | `@Profile("default")` — used when no profile is set |

---

## Spring Data

Spring Data is a family of Spring projects that standardizes common persistence operations across
technologies
such as JPA, MongoDB, JDBC, and Cassandra. It reduces repository boilerplate while allowing each
module to provide technology-specific features.

### Repository Interfaces

| Interface | Purpose |
|-----------|---------|
| `Repository<T, ID>` | Marker interface; identifies a Spring Data repository but declares no CRUD methods |
| `CrudRepository<T, ID>` | Basic create, read, update, and delete operations |
| `ListCrudRepository<T, ID>` | CRUD operations that return `List` where applicable |
| `PagingAndSortingRepository<T, ID>` | Paging and sorting operations |
| `ListPagingAndSortingRepository<T, ID>` | Paging and sorting operations that return `List` where applicable |
| `JpaRepository<T, ID>` | JPA-specific repository combining CRUD, paging, sorting, and additional JPA operations |

Spring Data modules may provide their own repository interfaces, such as `MongoRepository`.
The `@Repository` stereotype and the Spring Data `Repository` interface are different: one is an
annotation, the other is an interface contract.

### Spring Data JPA Setup

Spring Boot applications can add the JPA starter, which brings Spring Data JPA and a JPA provider
such as Hibernate:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
```

Mark persistent classes with `@Entity` and define a repository interface for each entity.
Spring Data supplies the repository implementation at runtime:

```java
@Entity
class Contact {
    @Id
    @GeneratedValue
    private Long id;
}

public interface ContactRepository extends CrudRepository<Contact, Long> {
}
```

Spring Boot usually discovers entities and repositories under the application class's package
automatically.
Use `@EntityScan` or `@EnableJpaRepositories` when they are outside the default scan.
Inject repositories into services to perform persistence operations.

### Derived Query Methods

Spring Data JPA derives queries by parsing repository method names.
The part before the first `By` describes the operation (such as `find`, `count`, or `exists`);
the criteria after `By` use entity properties and can be combined with `And` and `Or`.

```java
Optional<Person> findByEmail(String email);
List<Person> findByLastNameAndActiveTrue(String lastName);
List<Person> findDistinctByAgeGreaterThanOrderByNameAsc(int age);
List<Person> findByNameContainingIgnoreCase(String text);
```

Common criteria keywords include `Is`/`Equals`, `Between`, `LessThan`, `GreaterThan`, `IsNull`,
`IsNotNull`, `Like`,
`StartingWith`, `EndingWith`, `Containing`, `In`, `NotIn`, `True`, `False`, `Not`, and `IgnoreCase`.
`OrderBy<Property>Asc` or `Desc` specifies static ordering in the method name.

### JPA Auditing

Spring Data auditing records who created or last modified an entity and when.
Put the auditing fields in a `@MappedSuperclass`, register `AuditingEntityListener`, provide an
`AuditorAware` bean
for the user fields, and enable auditing.

#### 1. Base entity with audit columns

```java
import java.time.LocalDateTime;
import javax.persistence.Column;
import javax.persistence.EntityListeners;
import javax.persistence.MappedSuperclass;
import lombok.Data;
import org.springframework.data.annotation.CreatedBy;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.LastModifiedBy;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;

@Data
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public class BaseEntity {

    @CreatedDate
    @Column(updatable = false)
    private LocalDateTime createdAt;

    @CreatedBy
    @Column(updatable = false)
    private String createdBy;

    @LastModifiedDate
    @Column(insertable = false)
    private LocalDateTime updatedAt;

    @LastModifiedBy
    @Column(insertable = false)
    private String updatedBy;
}
```

#### 2. Auditor provider

`AuditorAware` tells Spring Data who the current user is. This example reads the name of the
logged-in Spring Security user:

```java
import java.util.Optional;
import org.springframework.data.domain.AuditorAware;
import org.springframework.security.core.Authentication;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.stereotype.Component;

@Component("auditAwareImpl")
public class AuditAwareImpl implements AuditorAware<String> {

    @Override
    public Optional<String> getCurrentAuditor() {
        Authentication authentication = SecurityContextHolder.getContext().getAuthentication();
        if (authentication == null || !authentication.isAuthenticated()) {
            return Optional.of("SYSTEM");
        }
        return Optional.of(authentication.getName());
    }
}
```

Without Spring Security, return the user from another source, such as a request header or a
fixed value.

#### 3. Entities extend the base class

```java
@Entity
public class Contact extends BaseEntity {
    @Id
    @GeneratedValue
    private Long id;

    private String name;
}
```

#### 4. Enable auditing

```java
@SpringBootApplication
@EnableJpaAuditing(auditorAwareRef = "auditAwareImpl")
public class EazyschoolApplication {

    public static void main(String[] args) {
        SpringApplication.run(EazyschoolApplication.class, args);
    }
}
```

`createdAt`, `updatedAt`, `createdBy`, and `updatedBy` are then populated automatically on save
and update.
Setting the bean name through `@Component("auditAwareImpl")` must match `auditorAwareRef`.
Spring Boot 2.0 uses `javax.*` imports and Lombok is optional; replace `@Data` with getters and
setters if Lombok is not used.

### Custom Bean Validation

For business-specific validation, define a constraint annotation linked to a
`ConstraintValidator`, then apply it to a model field.
The annotation must define `message`, `groups`, and `payload`; the validator implements the rule
in `isValid`.

```java
@Documented
@Constraint(validatedBy = StrongPasswordValidator.class)
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
public @interface StrongPassword {
    String message() default "Please choose a stronger password";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class StrongPasswordValidator
        implements ConstraintValidator<StrongPassword, String> {
    @Override
    public boolean isValid(String value, ConstraintValidatorContext context) {
        return value == null || !value.toLowerCase().contains("password");
    }
}
```

Apply it alongside standard constraints when appropriate; for example, use `@NotBlank` separately
if the custom validator treats `null` as valid so constraints remain composable.

---

## Spring Data JPA

### Entity Relationships

#### One-to-One

A one-to-one relationship associates one entity record with one record in another entity.
The owning side typically stores the foreign key using `@JoinColumn`:

```java
@Entity
class Person {
    @OneToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "address_id")
    private Address address;
}
```

#### Fetch and Cascade Options

`FetchType.LAZY` defers loading a related entity until it is accessed; `FetchType.EAGER` requests
that it be loaded with its owner.
JPA defaults to `EAGER` for to-one relationships and `LAZY` for to-many relationships.
Lazy loading may depend on provider behavior and access within an open persistence context.

Cascade options propagate selected entity state changes from parent to related entities.
There is no cascade by default; use cascading when the related entity's lifecycle is genuinely
owned by the parent.

| Cascade type | Propagated operation |
|--------------|----------------------|
| `PERSIST` | Children are saved when the parent is saved |
| `MERGE` | Children are merged when the parent is merged |
| `REMOVE` | Children are deleted when the parent is deleted |
| `REFRESH` | Children are reloaded when the parent is refreshed |
| `DETACH` | Children are detached when the parent is detached |
| `ALL` | All of the above |

Cascading is performed by Hibernate in the persistence context, not by database triggers. Using
the `EazyClass` (parent) and `Person` (child) tables:

- **PERSIST:** `save(eazyClass)` inserts both rows. Without `PERSIST`, flushing fails with
  `TransientObjectException`.

  `eazy_class`:

  | id | name |
  |---|---|
  | 1 | Java |

  `person`:

  | id | name | class_id |
  |---|---|---|
  | 456 | John | 1 |

- **MERGE:** a detached `person` 456 was renamed `John` to `Johnny`. `save(eazyClass)` with
  `MERGE` updates the row.
  Without `MERGE`, the rename is not saved.

  | person | name |
  |---|---|
  | 456 | Johnny |

- **REFRESH:** another process renamed `person` 456 to `Johnny` in the database.
  `refresh(eazyClass)` with `REFRESH` updates the in-memory `person`.

  | person (in memory) | name |
  |---|---|
  | 456 | Johnny |

- **REMOVE:** `delete(eazyClass)` runs `DELETE person 456` first, then `DELETE eazy_class 1`.

  | eazy_class | person |
  |---|---|
  | (empty) | (empty) |

- **DETACH:** `detach(eazyClass)` detaches `person` too, so later changes to `person` are not
  flushed.

- **ALL:** applies all of the above.

#### One-to-Many and Many-to-One

A one-to-many relationship means one parent can be associated with multiple children; each child
can belong to one parent.
In a bidirectional relationship, the child normally owns the relationship because its table
contains the foreign key.
`mappedBy` on the parent refers to the child field that owns it.

```java
@Entity
class Person {
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "class_id")
    private EazyClass eazyClass;
}

@Entity
class EazyClass {
    @OneToMany(mappedBy = "eazyClass", cascade = CascadeType.PERSIST)
    private Set<Person> persons = new HashSet<>();
}
```

`@JoinColumn` specifies the foreign-key column.
The `@ManyToOne` side owns the relationship; the `@OneToMany` side is inverse.
Choose cascade and fetch settings according to the required lifecycle and query behavior.

#### Many-to-Many

A many-to-many relationship associates multiple records on each side. JPA represents it with a
join table.
The side declaring `@JoinTable` owns the relationship; the other side uses `mappedBy`.

```java
@Entity
class Person {
    @ManyToMany
    @JoinTable(
        name = "person_courses",
        joinColumns = @JoinColumn(name = "person_id"),
        inverseJoinColumns = @JoinColumn(name = "course_id")
    )
    private Set<Course> courses = new HashSet<>();
}

@Entity
class Course {
    @ManyToMany(mappedBy = "courses")
    private Set<Person> persons = new HashSet<>();
}
```

The join table stores the associations separately, avoiding repeated course or person data in
either entity table.

### Sorting

Spring Data JPA supports sorting through repository methods, including repositories based on
`PagingAndSortingRepository` or `JpaRepository`.

- **Static sorting** is fixed in a derived method name or query:

  ```java
  List<Person> findByNameOrderByAgeDesc(String name);
  ```

- **Dynamic sorting** accepts a `Sort` argument, allowing the field and direction to be selected
  at runtime:

  ```java
  List<Person> findByName(String name, Sort sort);

  Sort sort = Sort.by("age").descending();
  ```

### Pagination

Add a `Pageable` parameter to paginate results. Page indexes are zero-based; `Page<T>` includes
page metadata as well as the content.

```java
Page<Person> findByName(String name, Pageable pageable);

Pageable pageable = PageRequest.of(0, 5, Sort.by("age").descending());
Page<Person> page = personRepository.findByName("John", pageable);
```

`Pageable` can combine pagination and dynamic sorting.

### Custom Queries

Derived query methods are convenient for straightforward conditions.
For custom queries, Spring Data JPA supports `@Query` on repository methods and named queries
declared on entity classes.

JPQL uses entity names and entity fields rather than database table and column names:

```java
@Query("SELECT p FROM Person p WHERE p.age > :age ORDER BY p.name DESC")
List<Person> findOlderThan(@Param("age") int age);
```

Use positional parameters such as `?1` or named parameters such as `:age`. For native SQL, set
`nativeQuery = true`:

```java
@Query(value = "SELECT * FROM person WHERE age > :age", nativeQuery = true)
List<Person> findOlderThanNative(@Param("age") int age);
```

`@NamedQuery` declares a JPQL query, while `@NamedNativeQuery` declares a native SQL query; both
can be placed on an entity.
Named queries are useful when keeping query definitions alongside entity metadata.

For repository queries that update or delete data, use `@Modifying` and execute the method
within a transaction:

```java
@Modifying
@Transactional
@Query("UPDATE Person p SET p.active = false WHERE p.id = :id")
int deactivateById(@Param("id") long id);
```

A transaction groups database operations into one unit of work.
With Spring's default transaction rules, unchecked exceptions trigger rollback;
configure rollback rules explicitly when checked exceptions must also roll back.

## CORS (Cross-Origin Resource Sharing)

CORS is a browser protection that blocks a script from calling a resource on a different origin.
It is not an attack. An origin differs when the scheme, domain, or port differs.

- `https://domain1.com` (UI) calling `https://domain2.com` (API) is blocked by default.

When a UI served from one server must call a REST API on another, allow it with `@CrossOrigin`,
placed on a class or method:

```java
@RestController
@CrossOrigin(origins = "http://localhost:8080")
public class ContactController {

    @GetMapping("/contacts")
    public List<Contact> getContacts() {
        return contactService.findAll();
    }
}
```

`origins` limits access to the listed origins. Use `origins = "*"` to allow any domain.
