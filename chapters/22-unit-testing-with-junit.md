# Chapter 22: Unit Testing with JUnit

A unit test checks one small piece of behavior in isolation. JUnit is a widely used Java testing framework. Tests give you quick feedback after edits and make refactoring safer. NetBeans can discover and run tests when the project has a compatible test framework dependency and source layout.

## 1. Test behavior, not implementation details

Suppose a calculator has an `add` method. A unit test should describe the expected result:

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import org.junit.jupiter.api.Test;

class CalculatorTest {
    @Test
    void addsTwoNumbers() {
        Calculator calculator = new Calculator();
        assertEquals(7, calculator.add(3, 4));
    }
}
```

The test has three parts: arrange objects and inputs, act by calling the method, and assert the outcome. Keep one clear behavior per test when possible.

## 2. Add JUnit to the build

For Maven, add a compatible JUnit Jupiter test dependency; for Gradle, use the test dependency configuration and enable the JUnit Platform. Chapter 14 and 15 show examples. Let the build tool manage the dependency so command line and CI can run the same tests. After changing configuration, reload the project.

Typical source locations are `src/test/java` for test classes and `src/main/java` for production classes. The test class and method naming conventions help the test runner discover tests.

## 3. Common assertions

```java
assertEquals(expected, actual);
assertTrue(condition);
assertFalse(condition);
assertNull(value);
assertNotNull(value);
```

Use meaningful messages if they make a failure easier to understand. Avoid assertions that merely repeat the implementation. For floating-point calculations, compare with a tolerance or use an appropriate assertion overload because binary floating point may not represent decimal fractions exactly.

## 4. Test exceptions and boundaries

JUnit can assert that a specific action throws an expected exception:

```java
import static org.junit.jupiter.api.Assertions.assertThrows;

@Test
void rejectsNegativeQuantity() {
    assertThrows(IllegalArgumentException.class,
            () -> new OrderLine("book", -1));
}
```

Test boundaries: empty strings, zero, minimum and maximum valid values, missing input, and invalid input. Choose cases based on the behavior contract rather than trying random values without a reason.

## 5. Run and debug tests in NetBeans

Use the test action on a project or individual test class. You can often run one test method from its gutter icon or context menu. If tests are not detected, verify the JUnit dependency, annotation import, test folder, and build configuration first. Read the Output window for the exact runner error.

When a test fails, compare expected and actual values. Run the single failing test while debugging, then the full suite after a fix. Tests should be repeatable and independent: avoid depending on a test's execution order or external services unless the test is specifically designed as an integration test.

## Exercises

### Exercise 1: Arrange, act, assert

In the `addsTwoNumbers` test, identify arrange, act, and assert.

**Answer:** Arrange creates `Calculator` and chooses `3` and `4`; act calls `add`; assert checks that the result is `7`.

### Exercise 2: Pick edge cases

For a method that divides two integers, name two useful test cases beyond a normal positive division.

**Answer:** Division by zero (expected exception or documented behavior) and negative values or a remainder case. The exact expectations depend on the method contract.

### Exercise 3: Floating point

Why might `assertEquals(0.3, 0.1 + 0.2)` fail with exact comparison?

**Answer:** Many decimal fractions are approximations in binary floating point. Use an assertion with a suitable tolerance, such as a small delta.

## Challenges

### Challenge 1: Test a greeting

Write a JUnit Jupiter test for `String greeting(String name)` that returns `Hello, Mina` for `Mina`.

**Answer:**

```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import org.junit.jupiter.api.Test;

class GreeterTest {
    @Test
    void includesTheName() {
        Greeter greeter = new Greeter();
        assertEquals("Hello, Mina", greeter.greeting("Mina"));
    }
}
```

### Challenge 2: Test invalid input

Assume `parseAge` throws `IllegalArgumentException` for nonnumeric text. Write a test for `"many"`.

**Answer:**

```java
import static org.junit.jupiter.api.Assertions.assertThrows;
import org.junit.jupiter.api.Test;

class AgeParserTest {
    @Test
    void rejectsNonNumericText() {
        assertThrows(IllegalArgumentException.class,
                () -> AgeParser.parseAge("many"));
    }
}
```

## Key takeaways

- A unit test checks a small, clearly stated behavior.
- Build files should manage JUnit dependencies.
- Prefer readable assertions and meaningful boundary cases.
- Keep tests repeatable and independent.
- Run the failing test alone to diagnose, then run the full suite.

## Further reading

- [JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/)
- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
