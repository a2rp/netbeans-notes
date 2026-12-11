# Chapter 09: Editor Basics and Code Navigation

## The editor understands Java structure

The NetBeans editor is more than a plain text box. It can recognize Java syntax, match braces, highlight errors, complete symbols, and navigate to declarations. These features are helpful, but the source file remains ordinary text that must still compile and behave correctly.

Example:

```java
public class Temperature {
    private double celsius;

    public Temperature(double celsius) {
        this.celsius = celsius;
    }

    public double toFahrenheit() {
        return celsius * 9.0 / 5.0 + 32.0;
    }
}
```

The editor can color keywords such as `public`, recognize the class and method boundaries, and help locate `toFahrenheit`. Color themes differ; do not infer that a particular color means a specific compiler error unless the editor message says so.

## Basic editing habits

- **Save often.** The tab may show an unsaved marker when the buffer differs from disk.
- **Use consistent indentation.** Follow the project style; let formatting tools help.
- **Keep lines readable.** Split complex expressions into named variables or helper methods.
- **Use meaningful names.** `totalPrice` explains intent better than `x`.
- **Read the full diagnostic.** A red underline marks a problem to inspect, not necessarily the exact location of the root cause.

For example, this is hard to scan:

```java
double total=a*b+c*d-e;
```

Named intermediate values clarify intent:

```java
double firstItemCost = firstPrice * firstQuantity;
double secondItemCost = secondPrice * secondQuantity;
double discount = 5.0;
double total = firstItemCost + secondItemCost - discount;
```

## Braces, indentation, and code folding

Java uses braces to define blocks. NetBeans can highlight a matching opening/closing brace and may let you collapse methods or classes. If a whole file suddenly looks nested incorrectly, check that every `{` has a matching `}` and that each method is inside the intended class.

Example of a balanced method:

```java
public int larger(int left, int right) {
    if (left > right) {
        return left;
    }
    return right;
}
```

Auto-formatting can align indentation, but it cannot decide whether the program's logic is correct. Use the format action shown in your installed version's menus/keymap; shortcuts vary by OS and custom keymap.

## Code completion

Code completion suggests types, methods, and members based on the text and project classpath. Type a partial expression and invoke the editor's completion action from the menu or displayed shortcut. Read the documentation/signature before accepting a suggestion.

For example, after typing:

```java
String message = "hello";
message.
```

the IDE may suggest methods available on `String`. A suggestion is not always the method you want; choose based on the method's return type and behavior.

If expected suggestions are missing, save the file, check imports, confirm the project has finished scanning, and inspect whether the required dependency or JDK is configured.

## Imports and compile errors

Java classes outside the current package may need imports. A class name with an unresolved symbol can mean:

- the type is misspelled;
- a required import is missing;
- the dependency is not in the project;
- the project JDK does not include the referenced API;
- the IDE is still indexing or has stale project metadata.

Do not accept an auto-import blindly if two libraries contain a type with the same simple name. Read the full package name and choose the intended class.

## Navigate declarations and usages

Useful navigation actions include:

- **Go to declaration:** find where a method or type is defined.
- **Find usages:** locate references to a symbol in the project.
- **Go to file/type:** search by class or filename.
- **Navigator:** view members in the current class.

For example, if `Temperature.toFahrenheit()` is called from three classes, Find Usages can help you understand the impact before changing its name or signature. Search results are only as complete as the sources and dependencies indexed by the IDE.

## Rename with refactoring

When renaming a Java class, method, or package, use a Java-aware refactoring action. It can update references that ordinary text replacement might miss. Preview the changed files, read the diff, then apply it and run tests.

Do not use a global replace for a common word such as `value`; it can alter comments, unrelated variables, test fixtures, or external strings. If you truly need a text replacement, scope it carefully and inspect every result.

## Exercises and answers

1. **Does code completion guarantee that the chosen method is correct?**  
   **Answer:** No. It lists possible symbols. Read the signature and understand the behavior before accepting one.

2. **Why use Find Usages before changing a method signature?**  
   **Answer:** It identifies call sites that may need updates and helps assess the change's impact.

3. **A Java type is underlined as unresolved. Name two possible causes.**  
   **Answer:** A missing import, missing dependency, misspelled class, incompatible JDK, or unfinished indexing could cause it.

4. **What is safer for renaming a class: plain text replacement or Java refactoring?**  
   **Answer:** Java refactoring, because it understands symbols and can update references while allowing you to inspect the changes.

## Challenge: read and improve a method

Improve this method's names and formatting without changing its result:

```java
public double calc(double a,double b){return a*b;}
```

### Example solution

```java
public double calculateArea(double width, double height) {
    return width * height;
}
```

This name is correct only if the method really calculates a rectangle's area. If it represents another operation, choose a name that describes that actual meaning. Good names express the domain, not just the implementation.

## Key takeaways

- The editor helps you read and navigate code, but builds/tests establish correctness.
- Use completion as a suggestion and inspect imports and signatures.
- Find usages before changing code with callers.
- Use language-aware refactoring and review the diff.

## Official references

- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
- [Apache NetBeans Java SE learning trail](https://netbeans.apache.org/front/main/help/)
