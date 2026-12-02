# Java Notes.

---

## 1. Classes & Objects.

### Class.
A class is a **blueprint for an object.** It encapsulates:
- **Variables** (data).
- **Methods** (code/behaviour).

### Instance Variables.
Each object has its own separate copy of instance variables.

### The `new` Operator.
- Dynamically allocates memory for an object at **runtime.**
- Returns a **reference** to the object (reference variable).

### Class vs Object.

| Class | Object |
|---|---|
| Logical construct. | Physical reality (exists in memory). |

### Reference Variables.

```java
Box b2 = new Box();  // new object created
Box b2 = b1;         // b1 and b2 now point to the same object
```

> When `b2 = b1`, no new object is created — both variables refer to the **same** object.

### Methods.
Inside instance methods, instance variables can be accessed **directly** — no dot (`.`) operator needed.

---

## 2. Constructors.

Constructors are methods with the **same name as the class.** They:
- Initialize an object after creation.
- Have an **implicit return type** (the class type itself).

### Types.

#### Default Constructor.
- Created **automatically** if no other constructor exists.
- Initializes fields to default values:

| Type | Default Value |
|---|---|
| `int` / `long` | `0` / `0L` |
| `char` | `\u0000` |
| `float` / `boolean` | `0.0f` / `false` |
| Reference types | `null` |

#### Parameterized Constructor.
- Created with parameters for **custom initialization.**

### Rules.
- Constructors **cannot** have a return type.
- Constructors **cannot** be called explicitly like regular methods.

---

## 3. Instance Variables vs Local Variables.

If a local variable and an instance variable share the same name, the **local variable hides** the instance variable within that scope.

> Use `this.variableName` to access the instance variable explicitly.

---

## 4. Garbage Collection.

- When an object has **no references** pointing to it, it becomes eligible for garbage collection.
- The JVM **destroys it automatically.**

### `finalize()`.
Called by the garbage collector **just before** an object is destroyed. Used to release resources.

```java
protected void finalize() {
    // release resources
}
```

---

## 5. Method Overloading.

**Same method name**, but different:
- Number of parameters, **or**
- Type of parameters.

### Rules.
- **Return type plays no role** in overloading.
- Java performs **automatic type conversion** if no exact match is found.

### Type Promotion Hierarchy.
```
byte → int → long → float → double
```

**Example:**
- `test(byte)` can call `test(int)` after promotion.
- `test(int)` can call `test(double)` if no exact match.

### Advantage.
Allows a cleaner API — e.g., `abs(int)` and `abs(double)` under the same name.

---

## 6. Using Objects as Parameters.

- Class types can be used just like built-in data types.
- Objects can be passed to constructors (to copy another object's values).

### Call by Value.
- **Primitive** data is passed by value.
- Changes inside the method do **not** affect the original.

### Call by Reference.
- **Objects** are passed by reference.
- Changes made inside the method **affect** the original object.

### Returning Objects.

```java
obj2 = obj1.inc(obj2);
```

The `inc()` method receives an object, performs operations, and returns a reference to the (possibly modified) object.

---

## 7. Access Control.

| Modifier | Accessible From |
|---|---|
| `public` | Everywhere. |
| `private` | Same class only. |
| `protected` | Same package + subclasses. |
| default *(no modifier)* | Same package only (package-private). |

### Getters.
- Methods that provide **controlled access** to private variables.
- Variables are kept `private`; getters expose them safely.

---

## 8. Static.

A `static` member belongs to the **class**, not to any individual object. It is shared across all instances.

> **Note:** An outer class can never be `static`.

### Static Methods.
- Can only directly call **other static methods.**
- Can only directly access **static variables.**
- Cannot use `this` or `super`.
- Accessing a non-static variable without an object reference causes a **compile-time error.**

### Static Block.
Used to initialize static variables. Runs once when the class is loaded.

```java
static {
    // initialize static variables
}
```

Other ways to initialize static variables:
- Direct initialization at declaration.
- Using a private static method.

---

## 9. Final.

### `final` Variables.
- Fields written in **ALL_CAPS** (constants).
- For objects: the reference is final, but the **object's internal data can still be changed.**
- Can also be applied to parameters and local variables.

### `final` Methods.
- **Prevents overriding** in subclasses.
- Allows **early binding** — method call resolved at **compile time.**
- Provides performance enhancement (compiler/JVM can optimize better).

### `final` Classes.
- **Prevents inheritance** — no class can extend a `final` class.

```java
final class A { }
```

### Binding Summary.

| Type | Binding | Resolved At |
|---|---|---|
| `final` methods | Early binding. | Compile time. |
| Non-final overridden methods | Late binding. | Runtime. |

---

## 10. Nested & Inner Classes.

### Scope.
The scope of an inner class is **bounded by its enclosing class.**

### Access.
- Nested class **can** access members of the enclosing class.
- Enclosing class **cannot** access members of the nested class.

### Types.

| Type | Description |
|---|---|
| Static nested class. | Does not require an object of outer class (seldom used). |
| Non-static inner class. | Requires an object of the outer class. |

- Inner class objects are only valid **within the context of the outer class.**
- Commonly used for **event handling.**

---

## 11. String Class.

### Basics.
- `String` is the most commonly used class in Java.
- String literals are stored in the **String constant pool** (not the heap) — for storage efficiency.
- Strings are **immutable** — cannot be changed after creation.

### Modification.
- To alter a string, a **new object must be created.**
- Use `StringBuilder` or `StringBuffer` for frequent concatenation (both are mutable).

### Operators.
- `+` → concatenation operator.

### Common Methods.

| Method | Purpose |
|---|---|
| `equals()` | Compares string content. |
| `length()` | Returns character count. |
| `charAt(int i)` | Returns character at index `i`. |

### Storage.
- String pool stores reusable string constants.
- Arrays can also be used to store multiple strings.

---

## 12. Command Line Arguments.

```java
public static void main(String[] args)
```

- `args` → the argument list passed at runtime.
- `args.length` → total number of arguments.
- `args[0]`, `args[1]`, … → individual arguments.

---

## 13. Inheritance (Is-A).

Allows **hierarchical classification** — a subclass inherits members of its superclass.

### Rules.
- Subclass inherits all non-private members of the superclass.
- **No multiple inheritance** through classes (a class can extend only one class).
- Subclass **cannot** access `private` members of the superclass.
- A superclass reference can hold a subclass object, but can only access members defined in the superclass or overridden in the subclass.

### `super` Keyword.

| Usage | Purpose |
|---|---|
| `super()` | Calls the superclass constructor. |
| `super.member` | Accesses a superclass member hidden/overridden by subclass. |

### Constructors & Inheritance.
- Constructors execute in **class hierarchy order** (constructor chaining).
- If `super()` is not explicitly called, the compiler inserts a default `super()` automatically.
- `super()` must be the **very first statement** in a constructor.

---

## 14. Method Overriding.

### Requirements.
- Subclass and superclass must have the **same method name** and **same signature (parameters).**

### Notes.
- When a subclass overrides a method, the **subclass version** is executed.
- Use `super.methodName()` to explicitly call the **parent version.**

---

## 15. Dynamic Method Dispatch.

A call to an overridden method is **resolved at runtime** (not compile time).

### Mechanism.
- A superclass reference points to a subclass object.
- The JVM determines which version of the method to run based on the **actual object type** at runtime.

### Outcome.
Overridden methods enable **runtime polymorphism** — flexible and powerful.

---

## 16. Abstract Classes.

- Declared with the `abstract` keyword.
- May contain both **abstract** (unimplemented) and **concrete** (implemented) methods.
- **Cannot be instantiated** directly.
- Can be used to **create reference variables.**

### Rules.
- Abstract **constructors** are not allowed (but regular constructors in abstract classes are fine).
- Abstract **static methods** are not allowed.
- Subclasses must either:
  - Implement **all** abstract methods, or
  - Declare themselves `abstract`.

---

## 17. Object Class.

- Every class in Java implicitly extends the `Object` class (from `java.lang`).
- An `Object` reference can refer to **any** Java object.

### Key Methods Inherited from `Object`.

| Method | Purpose |
|---|---|
| `getClass()` | Returns the runtime class. |
| `clone()` | Creates a copy of the object. |
| `equals()` | Checks equality. |
| `hashCode()` | Returns hash code. |
| `toString()` | Returns string representation. |

---

## 18. Packages.

A package is a **container for related classes and sub-packages.**

### Declaration Syntax.
```java
package MyPackage;
package pkg1[.pkg2][.pkg3];
```

### Access Rules.

| Modifier | Scope |
|---|---|
| `private` | Same class. |
| default | Same package. |
| `protected` | Same package + subclasses. |
| `public` | Everywhere. |

### Import Syntax.
```java
import pkg1[.pkg2].ClassName;  // specific class
import pkg1[.pkg2].*;          // all classes in package
```

---

## 19. Interfaces.

An interface is a **blueprint of shared functionality** — pure abstraction. Interfaces are unrelated to the class hierarchy.

### Members.
- `public static final` constants (implicitly).
- All methods are `public`.
- All methods are **abstract by default** (before Java 8).
- Methods are declared **without a body.**

### Implementation.
```java
class A implements InterfaceName { ... }
```

- Partial implementation → class must be declared `abstract`.
- A class can implement **multiple interfaces** (multiple inheritance of behaviour).

### Interface References.
Methods are looked up **dynamically** at runtime → runtime polymorphism.

---

## 20. Nested Interfaces.

An interface declared **inside a class or another interface.**

### Access.
```java
A.InterfaceName                            // accessing the nested interface
class B implements A.InterfaceName { ... } // implementing it
```

### Access Modifiers.
Unlike top-level interfaces (which can only be `public`), nested interfaces can be `public`, `private`, or `protected`.

---

## 21. Variables in Interfaces.

Only **shared constants** are allowed. All variables in interfaces are implicitly:
- `public`.
- `static`.
- `final`.

---

## 22. Default Methods (Java 8+).

Interfaces can now have methods **with a body** using the `default` keyword. This allows interfaces to evolve without breaking existing implementing classes.

### Conflict Rules (Multiple Interfaces).

| Situation | Result |
|---|---|
| Class defines its own version. | Class method wins. |
| Only one interface has the default. | No conflict. |
| Two interfaces have same default, class doesn't override. | Compile-time error — class must override. |

### Resolving Conflicts.
```java
InterfaceName.super.method();
```

---

## 23. Static Methods in Interfaces (Java 8+).

Interfaces can contain **static utility methods** with a body.

```java
InterfaceName.staticMethod();
```

No instance or implementing class is needed to call them.

---

## 24. Loose Coupling.

Loose coupling can be achieved through:
- **Abstract classes.**
- **Interfaces.**

These define contracts without binding to a specific implementation, allowing components to depend on abstractions rather than concrete classes.

---

## 25. Exception Handling.

An **exception** is an abnormal condition that arises at runtime or compile time.

- Java chooses to handle or pass it on.
- **Java Runtime Environment (JRE)** issues → **Errors.**
- **Exceptions** → issues generated by code.

### Keywords.
- `try`, `catch`, `finally`, `throw`, `throws`.

### Types of Exceptions.

#### Checked Exceptions (Compile-time).
- Caught at **compile time.**
- Need to be handled.
- Examples: `FileNotFoundException`, `IOException`, `ClassNotFoundException`.
- Code logic errors — these are **recoverable.**

#### Unchecked Exceptions (Runtime).
- Caught at **runtime.**
- No need to handle (not mandatory).
- Programming errors — **not recoverable.**
- Examples: `ArithmeticException`, `NullPointerException`, `ArrayIndexOutOfBoundsException`.

### Throwable Class.
- All exceptions are subclasses of `Throwable`.
- `Throwable` has two branches:

| Branch | Description |
|---|---|
| `Exception` | Can be contained/handled. |
| `Error` | Cannot be contained — e.g., `StackOverflowError`. |

- **Errors** represent abnormal conditions related to the runtime environment.
- Errors are serious; they **cannot be customized.**

### `try` and `catch`.
- Used to handle exceptions.
- Allows the user to handle exceptions.
- **Prevents the program from terminating.**

---

## 26. try / catch Block Behaviour.

- Exception thrown in the `try` block.
- Following statements in the `try` block are **not executed.**
- Control goes to the `catch` block.
- After the `catch` block executes, control goes to the code which follows the `try/catch` block.

### Goal of Catch Clauses.
Resolve the exceptional condition and **continue as if the error didn't happen.**

---

## 27. Multiple Catch Clauses.

- Exception thrown — each statement is inspected **in order.**
- **First clause** to match with the exception is executed; the rest are ignored.
- Exceptions of **subclasses** in multiple catch clauses must come **before superclasses.**
- Otherwise, an **unreachable code error** will occur in Java.

---

## 28. Nested try Statements.

- Outer `try` → inner `try`.
- Inner `try` — if no catch matches → outer `try` catches are matched with it.
- Nested `try` — less obvious way — **method calls inside outer try.**

---

## 29. `throw` Keyword.

Used to **generate exceptions manually.**

```java
throw e;
throw new NullPointerException();  // or ("msg")
```

- Can rethrow using `throw`.

---

## 30. `throws` Clause.

- Tells the compiler the **type of exception a method might throw.**
- Used in **method definitions.**
- **Not used** for Runtime Exceptions and Errors.

---

## 31. `finally`.

- Used to execute statements **whether or not** a `try/catch` block takes place (in case of exception or no exception).
- Used for **closing files, releasing resources.**
- `finally` is **optional.**
- Complete control under `throw` exception/error — `finally` executes.
- If `return` is used in `try/catch` block, `finally` executes before returning.
- `finally` **not executed** in `System.exit()`, hardware crash, etc.

---

## 32. Own Exception Subclasses (Custom Exceptions).

You can create your own exception class by extending `Exception`.

### Structure.
- Has **2 constructors.**

```java
Exception()
Exception(String msg)
```

**Example:**

```java
class MyException extends Exception {
    MyException() { }
    MyException(String msg) { super(msg); }
}
```

- `MyException` extends `Exception` → **Checked Exception.**
- If it extends `RuntimeException` → **Unchecked Exception.**

### `Throwable` overrides `toString()` of Object.
Returns a **description of the exception.**

---

## 33. Chained Exceptions.

- Associate one **exception with another exception.**
- Event one can describe the **underlying cause.**
- Has **2 constructors and 2 methods.**

### Constructors.

```java
Throwable(Throwable causeExc)
Throwable(String msg, Throwable causeExc)
```

### Methods.

```java
Throwable getCause()
Throwable initCause(Throwable causeExc)
```

### Notes on `initCause()`.
- Can only be called **once.**
- If the constructor with `Throwable` is used, `initCause()` **cannot** be used — because the cause is already set, and `initCause()` can only be called once and only if the cause hasn't been set yet.

```java
// cause set via constructor — initCause() cannot be used after this
Throwable t = new Throwable(causeExc);
t.initCause(anotherCause); // ❌ throws IllegalStateException
```

```java
// cause NOT set via constructor — initCause() can be used once
Throwable t = new Throwable();
t.initCause(causeExc); // ✅ works
```

- `initCause()` is for **legacy systems** that don't support `Throwable` cause constructors.

### Chained Exception Depth.
- Chained exceptions can go to **any depth.**
- A **long chain** is poor design.

---

## 34. Optional Class (Java 8+).

### Problem Before Java 8.
Developers relied on `null` to represent the absence of a value, which often caused `NullPointerException` and application crashes at runtime.

```java
// Without Optional — causes NullPointerException
String[] words = new String[10];
String word = words[5].toLowerCase(); // ❌ NullPointerException
```

### What is Optional.
A container object that may or may not contain a value. It is part of the `java.util` package, introduced in **Java 8.**

- Helps **avoid `NullPointerException`.**
- Improves **code readability.**
- Forces programmers to **explicitly handle** the absence of a value.

### Creating an Optional Object.

```java
Optional<String> empty   = Optional.empty();           // empty Optional
Optional<String> present = Optional.of("Hello");       // must be non-null
Optional<String> maybe   = Optional.ofNullable(value); // can be null
```

| Method | Description |
|---|---|
| `Optional.empty()` | Returns an empty Optional. |
| `Optional.of(value)` | Wraps a non-null value; throws `NullPointerException` if null. |
| `Optional.ofNullable(value)` | Wraps a value that may or may not be null. |

### Common Methods.

```java
optional.isPresent()        // true if value is present
optional.get()              // retrieves the value
optional.orElse("default")  // returns value or a default if empty
optional.ifPresent(v -> ...) // executes action only if value is present
```

**Example:**

```java
Optional<String> opt = Optional.ofNullable(words[5]);
opt.ifPresent(w -> System.out.println(w.toLowerCase())); // ✅ safe
```

### How Optional Improved Java.

- **Eliminates null checks** — no more `if (x != null)` clutter.
- **Prevents `NullPointerException`** — absence of value is handled explicitly.
- **Cleaner API design** — methods can clearly communicate that a return value may be absent.
- **Works with streams** — chains operations using `map()`, `flatMap()`, `filter()`.

```java
Optional<String> name = Optional.of("java");
String result = name.map(String::toUpperCase).orElse("unknown");
System.out.println(result); // JAVA
```

### Java 9 Improvements.

| Method | Description |
|---|---|
| `ifPresentOrElse(action, emptyAction)` | Performs one action if value present, another if absent. |
| `or(supplier)` | Returns another Optional lazily if value is not present. |

### Java 10 Addition.

| Method | Description |
|---|---|
| `orElseThrow()` | Returns value if present, otherwise throws `NoSuchElementException`. Preferred over `get()`. |

---

*End of Notes.*
