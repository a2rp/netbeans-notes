# Chapter 11: Code Completion, Formatting, and Templates

## Make the editor work for you

Code completion, formatting, and templates reduce repetitive typing and make source code easier to scan. They do not replace understanding: always review generated code and confirm that it matches the project's style and behavior.

## Code completion

When you type a class or member name, NetBeans can suggest matching symbols from the project and its dependencies. For example:

```java
String title = "NetBeans";
title.
```

Completion can show methods supported by `String`. Select a method only after checking its name, parameters, and return type. If `toUpperCase()` is selected, a complete example is:

```java
String displayTitle = title.toUpperCase();
System.out.println(displayTitle);
```

Expected output:

```text
NETBEANS
```

If suggestions are missing, check that the file is saved, the project has finished scanning, imports are correct, and the type is available on the project's classpath.

## Imports and quick fixes

If a type is unresolved, the IDE may offer an import or another quick fix. Inspect the full qualified class name before accepting. Two dependencies can expose classes with the same simple name. For example, an app may have `java.util.Date` and a date class from another library; the correct choice depends on the API being used.

An import changes which type a short name refers to:

```java
import java.util.ArrayList;
import java.util.List;

List<String> names = new ArrayList<>();
names.add("Mina");
```

The angle-bracket type parameter `<String>` tells the compiler that this list is intended to contain strings. Completion may help create this expression, but it cannot decide whether a list is the right data structure for the application.

## Formatting and indentation

Formatting aligns whitespace and may apply configured rules. It should not change program behavior, but inspect a large formatting diff before committing because unrelated line changes make reviews harder.

Before formatting, this code is difficult to read:

```java
if(total>limit){System.out.println("over");}else{System.out.println("ok");}
```

After formatting:

```java
if (total > limit) {
    System.out.println("over");
} else {
    System.out.println("ok");
}
```

Use the Format action from your installed NetBeans menus or keymap. You can review editor indentation and formatting settings in the IDE options. Teams should agree on shared formatting rules and, where possible, configure them in a project-level file or build plugin rather than relying only on each person's IDE profile.

## Code templates

Templates expand a short abbreviation into a repeated code pattern. NetBeans includes language templates and may allow customization. The exact trigger and template list can vary by release and keymap; inspect the editor template settings or use the completion/action list to see what is available.

For example, a template may generate a `for` loop structure. The generated loop is only a starting point:

```java
for (int index = 0; index < names.size(); index++) {
    System.out.println(names.get(index));
}
```

Read the bounds carefully. `index < names.size()` stops before an invalid index equal to the list size. A generated template can contain placeholder names that must be replaced.

## Generate getters, constructors, and overrides thoughtfully

The IDE can generate common Java members, such as constructors, getters, setters, and `toString` methods. Generated code can save typing, but choose only members that fit the class design. For an immutable value object, generating setters may undermine the design. For a large class, a generated `toString` that prints secrets or personal information can create a logging risk.

Example immutable class:

```java
public final class Book {
    private final String title;

    public Book(String title) {
        this.title = title;
    }

    public String getTitle() {
        return title;
    }
}
```

There is no setter, so the title cannot be reassigned through a setter after construction. Whether this is appropriate depends on the class's intended behavior.

## Exercises and answers

1. **A completion suggestion has the correct name but an unexpected return type. Should you accept it?**  
   **Answer:** No. Read the method signature and choose the operation that matches the intended result.

2. **Why inspect a large formatting diff?**  
   **Answer:** It may contain unrelated whitespace changes, making the real logic change harder to review.

3. **When can generated getters/setters be a poor choice?**  
   **Answer:** When the class should be immutable, when changing the value must preserve invariants, or when broad mutation would make the API unsafe.

4. **Why check a generated `toString()` before using it in production logs?**  
   **Answer:** It may include sensitive fields such as credentials, tokens, or personal information.

## Challenge: use completion, then review

Create a list of names, add two values, print each in uppercase, and format the code. Use completion where helpful, then explain which part was generated and which part you verified yourself.

### Example solution

```java
import java.util.ArrayList;
import java.util.List;

public class NamePrinter {
    public static void main(String[] args) {
        List<String> names = new ArrayList<>();
        names.add("Mina");
        names.add("Ravi");

        for (String name : names) {
            System.out.println(name.toUpperCase());
        }
    }
}
```

Expected output:

```text
MINA
RAVI
```

The editor can suggest `List`, `ArrayList`, `add`, and `toUpperCase`. You should still verify the imports, loop body, and output.

## Key takeaways

- Completion suggests available symbols; inspect signatures and imports.
- Formatting improves readability, but review broad diffs.
- Templates and generated members require human review.
- Put shared code-style rules where the whole team/build can use them.

## Official references

- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
- [Apache NetBeans help and learning trails](https://netbeans.apache.org/front/main/help/)
