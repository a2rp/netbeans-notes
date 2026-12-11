# Chapter 12: Refactoring and Safe Code Changes

Refactoring means improving the structure or readability of code while keeping its externally visible behavior the same. It is different from adding a feature or fixing a bug: those change what the program does. A refactor should make later changes easier without changing the result users already rely on.

NetBeans can help rename Java symbols, find usages, extract methods, move types, and perform other source-aware edits. The exact menu names and available actions can differ by NetBeans version, language support, and project type. Before accepting a large automated change, inspect its preview and review the resulting diff.

## 1. Make a safe starting point

Before refactoring:

1. Make sure the project builds and its relevant tests pass.
2. Save your work and make a Git commit or create a branch.
3. Choose one small improvement with a clear purpose.
4. Use a refactoring action that understands the language where possible.
5. Review every changed file, then build and run the tests again.

The small-step loop is:

```text
baseline -> one refactor -> inspect diff -> build/test -> keep or undo
```

If the build was already failing, record that fact first. Otherwise you cannot tell whether your change introduced a new problem.

## 2. Rename a symbol safely

Consider this method:

```java
class PriceCalculator {
    double calc(double price, int quantity) {
        return price * quantity;
    }
}
```

`calc` does not explain its purpose. A clearer name is `calculateSubtotal`.

In the Java editor, place the caret on the method name and use the IDE's **Refactor > Rename** action (the shortcut can vary by keymap). Enter the new name, inspect the preview, and apply it. A language-aware rename can update calls such as `calculator.calc(12.50, 3)` together with the declaration.

This is safer than replacing every occurrence of the text `calc`: a plain text replacement might also alter comments, unrelated identifiers, or text that only happens to contain those letters.

```java
class PriceCalculator {
    double calculateSubtotal(double price, int quantity) {
        return price * quantity;
    }
}
```

Use **Find Usages** before a change when you want to understand the impact. It searches references to the symbol, which is more useful than searching for a word that might occur in unrelated text.

### What automatic rename may not find

Code can refer to a class or method through a string, configuration file, reflection, generated source, or external system. For example:

```java
Class.forName("com.example.OldPlugin");
```

The IDE may not recognize that string as a Java type reference. After a rename, search the whole project for the old name and check configuration, tests, documentation, and generated-code rules manually.

## 3. Extract a method to name an idea

Long methods often mix several responsibilities. Extract Method moves a selected block into a new method and replaces the block with a call. For example:

```java
double price = 24.0;
int quantity = 3;
double discountRate = 0.10;

double subtotal = price * quantity;
double discount = subtotal * discountRate;
double total = subtotal - discount;
System.out.println("Total: " + total);
```

The calculation can become a named operation:

```java
static double calculateTotal(double price, int quantity, double discountRate) {
    double subtotal = price * quantity;
    double discount = subtotal * discountRate;
    return subtotal - discount;
}

double total = calculateTotal(24.0, 3, 0.10);
System.out.println("Total: " + total);
```

In NetBeans, select the statements to extract, choose the method-extraction refactoring, and check the proposed method name, parameters, return value, and visibility. Do not accept the generated signature without understanding it. In this example, the selected code needs `price`, `quantity`, and `discountRate`, so those become parameters; the result is returned as a `double`.

## 4. Introduce variables and constants

An expression can be hard to understand when it is embedded in a long line:

```java
double total = price * quantity * (1.0 - discountRate);
```

Named intermediate values make the steps visible:

```java
double subtotal = price * quantity;
double amountAfterDiscount = subtotal * (1.0 - discountRate);
double total = amountAfterDiscount;
```

For a value that should not change, use a constant with a meaningful name:

```java
private static final double STANDARD_TAX_RATE = 0.08;
```

NetBeans may offer **Introduce Variable** or **Introduce Constant** from the editor's refactoring menu. Check the selected expression and scope: introducing a constant in the wrong class or making it public unnecessarily can create a new design problem.

## 5. Move, delete, and change visibility carefully

When a class belongs in another package, a source-aware **Move** refactoring can update imports and references. Preview the package path and all affected files before applying it. Moving a type can still affect code that refers to its old fully qualified name from outside the project.

**Safe Delete** can check for usages before removing a type or member. Treat the result as evidence, not a guarantee: external callers, reflection, scripts, or configuration can use a name without a normal Java reference. If you are unsure, deprecate the API first or search the wider repository.

Reducing visibility (for example, `public` to package-private) can prevent unintended use, but it can also break tests or other modules. Make the change only when you understand the API boundary and can run the relevant checks.

## 6. Read the change as a diff

After applying a refactor, inspect the Git diff. Look for:

- unexpected files or broad changes;
- missed references to old names;
- changed method signatures or access modifiers;
- accidental edits to generated files;
- formatting changes that hide the meaningful edit.

Then rebuild and rerun tests. A refactor is successful when behavior remains stable and the code is easier to understand or change.

## Exercises

### Exercise 1: Choose the right operation

You want to change a Java method name and update its calls. Should you use a language-aware rename or a global text replacement?

**Answer:** Use the IDE's symbol-aware Rename refactoring, review its preview, and search manually for string-based/configuration references that the Java parser may not know about.

### Exercise 2: Identify extraction inputs

For `subtotal = price * quantity;`, you extract the statement into a method that returns `subtotal`. Which values should be parameters, and what should the method return?

**Answer:** `price` and `quantity` are parameters. The method should return the calculated value, for example `double calculateSubtotal(double price, int quantity)`.

### Exercise 3: Plan a safe refactor

Your project has no tests and currently fails to compile. List two steps to take before a large rename.

**Answer:** First, capture the existing failure (error text and affected files) so it is a baseline. Then make a Git checkpoint and perform a small rename with a preview. Fixing the baseline or adding a focused test before broad changes is even better.

## Challenges

### Challenge 1: Refactor a calculation

Start with:

```java
double result = unitPrice * count * (1 - discount);
```

Make the computation easier to read and put it in a method. Keep the result identical for the same inputs.

**One possible answer:**

```java
static double calculateDiscountedTotal(
        double unitPrice, int count, double discountRate) {
    double subtotal = unitPrice * count;
    double discountAmount = subtotal * discountRate;
    return subtotal - discountAmount;
}

double result = calculateDiscountedTotal(15.0, 2, 0.10);
```

For these values, the subtotal is `30.0`, the discount is `3.0`, and the result is `27.0`.

### Challenge 2: Verify behavior

Write a tiny check for the calculation, refactor the code, and run the check again.

**One possible answer (without a testing library):**

```java
static void checkDiscountedTotal() {
    double actual = calculateDiscountedTotal(15.0, 2, 0.10);
    if (Math.abs(actual - 27.0) > 0.000001) {
        throw new AssertionError("Expected 27.0 but got " + actual);
    }
}
```

This example uses a tolerance because decimal fractions are not always represented exactly in binary floating-point. Later testing chapters introduce JUnit assertions for the same idea.

## Key takeaways

- Refactoring improves internal structure while preserving behavior.
- Prefer symbol-aware IDE actions over blind text replacement.
- Preview changes, inspect the diff, and rerun builds and tests.
- Search manually for names stored in strings, configuration, scripts, or generated sources.
- Small changes with a known baseline are easier to trust and undo.

## Further reading

- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
- [Apache NetBeans: Code navigation and refactoring tutorial](https://netbeans.apache.org/tutorial/main/kb/docs/java/editor-codereference/)
- [Apache NetBeans: Inspect and transform code](https://netbeans.apache.org/tutorial/main/kb/docs/java/editor-inspect-transform/)
