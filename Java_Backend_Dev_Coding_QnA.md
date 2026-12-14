# Java Interview Q&A

## 1. Write a JUnit test for `sum(int a, int b)`

```java
public int sum(int a, int b) {
    return a + b;
}
```

**Answer (JUnit 5):**

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class CalculatorTest {

    private final Calculator calc = new Calculator();

    @Test
    void sum_positiveNumbers() {
        assertEquals(5, calc.sum(2, 3));
    }

    @Test
    void sum_negativeNumbers() {
        assertEquals(-5, calc.sum(-2, -3));
    }

    @Test
    void sum_mixedSigns() {
        assertEquals(0, calc.sum(5, -5));
    }

    @Test
    void sum_withZero() {
        assertEquals(7, calc.sum(7, 0));
    }

    @Test
    void sum_overflowWrapsAround() {
        assertEquals(Integer.MIN_VALUE, calc.sum(Integer.MAX_VALUE, 1));
    }
}
```

Cover positive, negative, zero and overflow cases. `int` overflow does not throw, it silently wraps.

---

## 2. Will this compile? What is the output?

```java
class sample {
    static void test(int x)     { System.out.println("int"); }
    static void test(Integer x) { System.out.println("Integer"); }
    static void test(long x)    { System.out.println("long"); }

    public static void main(String args[]) {
        test(1);
        test(null);
    }
}
```

**Answer:** It compiles. Output:

```
int
Integer
```

- `test(1)`: phase 1 of overload resolution (no boxing or unboxing) finds an exact match, `test(int)`.
- `test(null)`: `null` cannot be converted to a primitive (`int` or `long`), so only `test(Integer)` is applicable.

---

## 3. What happens when a class implements two interfaces with the same default method?

```java
interface a {
    default void display() { System.out.println("inside a"); }
}
interface b {
    default void display() { System.out.println("inside b"); }
}
class x implements a, b {
}
```

**Answer:** `class x` gives a **compile error** (the "diamond problem"). It inherits two unrelated default methods with the same signature, and the compiler cannot choose one. (The snippet also needs the `void` return type and `System.out.println` instead of `syso`.)

**Fix:** override the method in `x` and pick one, or call both explicitly:

```java
class x implements a, b {
    @Override
    public void display() {
        a.super.display();   // calls a's version
        b.super.display();   // calls b's version
    }
}
```

---

## 4. Which overload is called? (instance methods)

```java
void test(int x)     { System.out.println("int"); }
void test(Integer x) { System.out.println("Integer"); }
void test(long x)    { System.out.println("long"); }

test(1);     // Which overload?
test(null);  // Which overload?
```

**Answer:**

- `test(1)` calls **`test(int)`**. An exact primitive match wins in phase 1, before widening to `long` or boxing to `Integer`.
- `test(null)` calls **`test(Integer)`**. `null` can't be a primitive, so only the reference type fits.

Overload resolution order: exact match or widening, then boxing/unboxing, then varargs.

---

## 5. Sum of the squares of the even numbers

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6);
```

**Answer:**

```java
int result = numbers.stream()
        .filter(n -> n % 2 == 0)
        .mapToInt(n -> n * n)
        .sum();

System.out.println(result); // 56  (4 + 16 + 36)
```

---

## 6. How do I pull out the Fibonacci series positions in this array?

```java
List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5, 6);
```

**Answer:** The Fibonacci numbers in the list are **1, 2, 3, 5**. At indices **0, 1, 2, 4** (positions 1, 2, 3, 5 if counting from 1).

```java
Set<Integer> fib = new HashSet<>();
int a = 1, b = 2;
int max = Collections.max(numbers);
while (a <= max) {
    fib.add(a);
    int next = a + b;
    a = b;
    b = next;
}

List<Integer> indexes = IntStream.range(0, numbers.size())
        .filter(i -> fib.contains(numbers.get(i)))
        .boxed()
        .collect(Collectors.toList());

System.out.println(indexes); // [0, 1, 2, 4]
```

---

## 7. What does this print?

```java
List<String> strings = new ArrayList<>();
List<Integer> integers = new ArrayList<>();
System.out.println(strings.getClass() == integers.getClass());
```

**Answer:** `true`.

Because of **type erasure**, generics exist only at compile time. At runtime both are plain `ArrayList`, so `getClass()` returns the same `Class` object.

---

## 8. How do I count each character in a string using Stream?

```java
String word = "Pneumonoultramicroscopicsilicovolcanoconiosis";
```

**Answer:**

```java
Map<Character, Long> counts = word.chars()
        .mapToObj(c -> (char) c)
        .collect(Collectors.groupingBy(
                Function.identity(),
                LinkedHashMap::new,
                Collectors.counting()));

System.out.println(counts);
```

Output (case-sensitive, insertion order):

```
{P=1, n=4, e=1, u=2, m=2, o=9, l=3, t=1, r=2, a=2, i=6, c=6, s=4, p=1, v=1}
```

For a case-insensitive count, use `word.toLowerCase().chars()`.

---

## 9. How do I list all prime numbers in this array?

```java
int[] intArr = {1, 23, 6, 4, 11, 8, 9, 11, 23, 6, 7, 4, 21, 25};
```

**Answer:**

```java
static boolean isPrime(int n) {
    if (n < 2) return false;
    return IntStream.rangeClosed(2, (int) Math.sqrt(n))
                    .noneMatch(i -> n % i == 0);
}

List<Integer> primes = Arrays.stream(intArr)
        .filter(Main::isPrime)
        .boxed()
        .collect(Collectors.toList());

System.out.println(primes); // [23, 11, 11, 23, 7]
```

Add `.distinct()` before `.boxed()` to get unique primes: `[23, 11, 7]`.

Note: 1 is not prime, 21 = 3×7, and 25 = 5×5.

---

## 10. How do I write JUnit tests for `div(Integer a, Integer b)` with different inputs and outputs?

The method body is not given (`...`), so this assumes the simplest implementation:

```java
Integer div(Integer a, Integer b) {
    return a / b;
}
```

**Answer:**

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class DivTest {

    private final MathUtil m = new MathUtil();

    @Test
    void div_10_by_2_returns_5() {
        assertEquals(5, m.div(10, 2));
    }

    @Test
    void div_2_by_10_returns_0_integerDivision() {
        assertEquals(0, m.div(2, 10));
    }

    @Test
    void div_nullNumerator_throwsNPE() {
        assertThrows(NullPointerException.class, () -> m.div(null, 2));
    }

    @Test
    void div_nullDenominator_throwsNPE() {
        assertThrows(NullPointerException.class, () -> m.div(2, null));
    }

    @Test
    void div_byZero_throwsArithmeticException() {
        assertThrows(ArithmeticException.class, () -> m.div(10, 0));
    }

    @Test
    void div_10_by_minus1_returns_minus10() {
        assertEquals(-10, m.div(10, -1));
    }
}
```

| Input | Expected result |
|---|---|
| `div(10, 2)` | `5` |
| `div(2, 10)` | `0` (integer division) |
| `div(null, 2)` | `NullPointerException` (unboxing) |
| `div(2, null)` | `NullPointerException` (unboxing) |
| `div(10, 0)` | `ArithmeticException: / by zero` |
| `div(10, -1)` | `-10` |

If your implementation validates input and throws `IllegalArgumentException` for nulls, change the two null tests accordingly.

---

## 11. How do I remove the null values using streams?

```java
List<String> mobiles = List.of("123", "456", " 123 ", "  ", null, "789");
```

**Answer:** The snippet as written throws a **`NullPointerException` at `List.of(...)`**, because immutable collections reject `null`. Use `Arrays.asList` (or a mutable list) instead:

```java
List<String> mobiles = Arrays.asList("123", "456", " 123 ", "  ", null, "789");

List<String> result = mobiles.stream()
        .filter(Objects::nonNull)
        .collect(Collectors.toList());

System.out.println(result); // [123, 456,  123 ,   , 789]
```

To also drop blank strings and trim whitespace:

```java
List<String> clean = mobiles.stream()
        .filter(Objects::nonNull)
        .map(String::trim)
        .filter(s -> !s.isEmpty())
        .collect(Collectors.toList());

System.out.println(clean); // [123, 456, 123, 789]
```

---

## 12. How do I group a list of `Order` records into `Map<Boolean, List<Order>>` by paid status?

```java
record Order(long id, boolean paid) {}

List<Order> orders = List.of(
    new Order(1L, true),
    new Order(2L, false),
    new Order(3L, true),
    new Order(4L, false),
    new Order(5L, true)
);
```

**Answer:**

```java
Map<Boolean, List<Order>> result = orders.stream()
        .collect(Collectors.groupingBy(Order::paid));

System.out.println(result);
```

Expected output:

```
{
  true=[Order[id=1, paid=true], Order[id=3, paid=true], Order[id=5, paid=true]],
  false=[Order[id=2, paid=false], Order[id=4, paid=false]]
}
```

`Collectors.partitioningBy(Order::paid)` is a good alternative for a boolean split. It always contains both `true` and `false` keys, even when one list is empty, and the keys print in `false`, `true` order.
