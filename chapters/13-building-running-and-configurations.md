# Chapter 13: Building, Running, and Configurations

Building turns source code into something the project can run or package. Running starts the selected application. NetBeans provides buttons and menus for these tasks, but the IDE is coordinating a build tool such as Maven, Gradle, or Ant. Understanding that distinction helps when an IDE action fails: the build output usually tells you what the underlying tool attempted.

## 1. Build versus run

- **Build** compiles source files and performs configured checks or packaging steps.
- **Run** builds when needed, then starts the configured main class or application server.
- **Clean and Build** removes generated build output and creates it again. It can resolve stale-output problems, but it does not fix incorrect source code.

For a tiny Java program, the source might be `src/main/java/example/Hello.java`:

```java
package example;

public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello from NetBeans");
    }
}
```

The `main` method is the entry point. If a project contains several classes with `main` methods, the project needs to know which one to launch.

## 2. Use the project actions and inspect output

Select the project in the Projects window and use its context menu for **Build**, **Clean and Build**, or **Run**. Toolbar icons and keyboard shortcuts depend on your version and keymap. The Output window reports the build steps and compiler diagnostics.

When an action fails, read from the first meaningful error, not only the final “BUILD FAILED” line. For example:

```text
Hello.java:6: error: cannot find symbol
    System.out.println(message);
                       ^
symbol: variable message
```

This says the compiler cannot find a variable named `message` at that line. Fix the source or configuration that caused the first error, then build again.

## 3. Select the main class and arguments

For a plain Java application, configure the main class in the project's properties if NetBeans cannot select it automatically. The class must be on the runtime classpath and expose a valid entry point:

```java
public static void main(String[] args) {
    System.out.println("Arguments: " + args.length);
}
```

To test arguments, configure a run argument such as `Ada` and print it:

```java
public static void main(String[] args) {
    if (args.length == 0) {
        System.out.println("No name supplied");
        return;
    }
    System.out.println("Hello, " + args[0]);
}
```

Arguments are not the same as JVM options. Program arguments go to `args`; JVM options configure the Java runtime (for example, memory or system properties). Enter each in the appropriate project settings field.

## 4. Project properties and configurations

Project Properties expose settings such as the main class, source level, classpath, run arguments, and build actions. The available panels depend on whether the project uses Maven, Gradle, Ant, or a framework plugin.

Use a named configuration when the same code needs different runtime values, such as a local test endpoint and a staging endpoint. Keep secrets out of committed configuration. A run configuration is not a secure secret store.

For portable projects, prefer settings stored with the project or build tool. User-specific paths and local credentials should stay outside version control. Check the build file and `.gitignore` before committing configuration changes.

## 5. Clean builds and generated files

Generated output normally belongs in a build directory such as `target/` for Maven or `build/` for Gradle. It can usually be recreated and should not be edited by hand. If output seems stale:

1. Save source changes.
2. Read the Output window for the actual command and error.
3. Run Clean and Build once.
4. Check project JDK and dependencies if the failure remains.

Repeatedly cleaning without reading errors wastes time; a clean build cannot repair a missing dependency or syntax error.

## 6. Run from the command line too

The build tool's wrapper is a useful way to reproduce IDE problems outside the IDE. In a Maven project, for example:

```text
mvn test
```

In a Gradle project with the wrapper:

```text
./gradlew test
```

On Windows, the Gradle wrapper is normally invoked as `gradlew.bat test`. Use the command and wrapper appropriate to the project. A successful command-line build shows that the project configuration works independently of one IDE session.

## Exercises

### Exercise 1: Diagnose the first error

The Output window ends with `BUILD FAILED`, but a few lines earlier says `cannot find symbol: variable total` in `Invoice.java`. What should you inspect first?

**Answer:** Inspect the code around the reported line in `Invoice.java`: check whether `total` was declared, is in scope, and is spelled consistently. The final build-failed line is only a summary.

### Exercise 2: Main class or JVM option?

You want your program to receive `report.csv` as `args[0]`. Where does that value belong?

**Answer:** Put `report.csv` in the application's program arguments/run arguments setting, not in JVM options.

### Exercise 3: Stale output

The source is correct, but an old class seems to run. Name one reasonable IDE action and one thing to verify afterward.

**Answer:** Run Clean and Build, then verify that the run configuration points to the intended main class and project. Also inspect the Output window to ensure the clean build actually succeeded.

## Challenges

### Challenge 1: Read a command-line argument

Write a main method that prints `Hello, <name>` when a name is provided and prints `Usage: java Greeter <name>` otherwise.

**Answer:**

```java
public class Greeter {
    public static void main(String[] args) {
        if (args.length < 1) {
            System.out.println("Usage: java Greeter <name>");
            return;
        }
        System.out.println("Hello, " + args[0]);
    }
}
```

Configure `Mina` as a program argument and run. The expected output is `Hello, Mina`.

### Challenge 2: Reproduce an IDE build

Find whether your project uses Maven, Gradle, or Ant. Run the matching build command or wrapper from a terminal and compare its first error with the IDE Output window.

**Answer:** For Maven, start with `mvn test` or the project's Maven wrapper if present. For Gradle, use `gradlew.bat test` on Windows when the wrapper is committed. For Ant, inspect `build.xml` and its documented targets. The exact result depends on the project; the goal is to compare the same build, JDK, and error location.

## Key takeaways

- Build compiles and packages; Run starts an application.
- The Output window gives the real diagnostics; fix the first meaningful error.
- Keep application arguments, JVM options, and secrets in their proper places.
- Build-tool wrappers help reproduce IDE builds on another machine or in CI.
- Clean generated output only when useful, and never edit generated files as the source of truth.

## Further reading

- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
- [Apache Maven: Getting Started](https://maven.apache.org/guides/getting-started/)
- [Gradle: Building Java applications](https://docs.gradle.org/current/userguide/building_java_projects.html)
