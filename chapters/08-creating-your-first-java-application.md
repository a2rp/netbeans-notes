# Chapter 08: Creating Your First Java Application

## Goal

Create a tiny Java application in NetBeans, run it, change its output, and learn how the IDE, source code, compiler, and runtime fit together. This chapter assumes Chapters 02–04 are complete and the JDK/IDE start successfully.

## Create a project

1. Open NetBeans and choose **File → New Project**.
2. Select a Java application project type. If the wizard offers Maven and Gradle options, use the type requested by your course or team. For this first exercise, a simple Java application is enough.
3. Give it a clear name such as `hello-netbeans`.
4. Choose a development folder outside the NetBeans installation directory.
5. If prompted for a main class or package, choose a named package such as `com.example.hello` and a class name such as `HelloApp`.
6. Finish the wizard and wait for project initialization or dependency loading to complete.

The exact category labels can change by NetBeans version and installed plugins. Select the wizard whose description says it creates a runnable Java application. If no Java project category appears, confirm the required Java tooling/plugins are available for your installation.

## Write the first program

Open the generated main class. Replace its contents with this example, adjusting the `package` line only if the wizard generated a different package:

```java
package com.example.hello;

public class HelloApp {
    public static void main(String[] args) {
        System.out.println("Hello, NetBeans!");
        System.out.println("I am learning Java one step at a time.");
    }
}
```

Save the file. The `main` method is the entry point for this simple application. `System.out.println` writes one line of text to the program's output stream. The two statements produce two lines.

If you changed the class name, make sure the filename matches it: a public class named `HelloApp` belongs in `HelloApp.java`. If the package declaration does not match the folder, use the IDE's Java-aware refactoring or create the file in the correct package.

## Run the application

Use the project's **Run Project** action or its displayed keyboard shortcut. The IDE asks the configured build system to compile the source and launch the main class. Look at the Output window for both build messages and program output.

Expected program output:

```text
Hello, NetBeans!
I am learning Java one step at a time.
```

If the build succeeds but you cannot see these lines, inspect the correct output tab. Build output says what the compiler/build tool did; application output contains the text printed by your program.

## Add input and a method

Try a variable and a helper method:

```java
package com.example.hello;

public class HelloApp {
    public static void main(String[] args) {
        String learner = "Sam";
        printGreeting(learner);
    }

    private static void printGreeting(String name) {
        System.out.println("Welcome, " + name + "!");
    }
}
```

`learner` stores a `String`. `printGreeting` receives a parameter named `name`. The `+` operator joins text in this expression. The program prints `Welcome, Sam!`.

You can edit the value:

```java
String learner = "Asha";
```

Save and run again. This small edit-run cycle is the main programming workflow you will repeat throughout the course.

## Read the project tree

In Projects, expand the project and locate the source package and `HelloApp`. In Files, inspect the real project root and its build configuration. A Maven project typically contains `pom.xml`; a Gradle project typically contains a Gradle build file. The generated build output directory is not where you should manually edit source code.

The project wizard may generate comments, a test class, or extra files. Read the generated files before deleting them. A file that appears unused could contain project configuration.

## Understand build and run failures

### Missing semicolon

This statement is incomplete:

```java
System.out.println("Hello")
```

Java statements like this need a semicolon:

```java
System.out.println("Hello");
```

The editor or compiler usually reports the nearby line, but syntax errors can make the reported location appear after the actual mistake.

### Wrong class or package

If the runner cannot find the main class, check the public class name, filename, package declaration, and project run configuration. Use the generated main class as a working reference.

### Unsaved changes

If the output does not change after an edit, save the file and run again. Confirm the active project is the project you edited.

## Exercises and answers

1. **What method starts this simple Java application?**  
   **Answer:** `public static void main(String[] args)`.

2. **What does `System.out.println("Hi");` do?**  
   **Answer:** It writes `Hi` and then a line break to standard output.

3. **A public class is named `Greeting`. What should its source filename be?**  
   **Answer:** `Greeting.java`.

4. **The build succeeded, but the program text is missing from the editor. Where should you look?**  
   **Answer:** In the program output tab/window, not inside the Java source editor.

## Challenge: a two-line introduction

Modify the program to store your name and a learning goal in variables, then print both on separate lines using a helper method.

### Example solution

```java
package com.example.hello;

public class HelloApp {
    public static void main(String[] args) {
        String name = "Asha";
        String goal = "Build useful Java applications";
        printIntroduction(name, goal);
    }

    private static void printIntroduction(String name, String goal) {
        System.out.println("My name is " + name + ".");
        System.out.println("My goal is to " + goal + ".");
    }
}
```

Example output:

```text
My name is Asha.
My goal is to Build useful Java applications.
```

You may improve the sentence capitalization, for example by storing `build useful Java applications` in lowercase.

## Key takeaways

- A Java application's simple entry point is its `main` method.
- Save, build, run, and inspect program output after each small change.
- The public class name and source filename must agree.
- Use a named package and keep source separate from generated output.

## Official references

- [Apache NetBeans Java SE learning resources](https://netbeans.apache.org/front/main/help/)
- [Java language documentation](https://docs.oracle.com/en/java/)
- [Java launcher documentation](https://docs.oracle.com/en/java/javase/21/docs/specs/man/java.html)
