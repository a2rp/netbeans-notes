# Chapter 01: Introduction to the NetBeans IDE

## What is an IDE?

An **integrated development environment (IDE)** is an application that puts common programming tools in one place. Instead of switching between a text editor, terminal, build command, and debugger for every small task, an IDE connects those tools and understands the project you are working on.

Apache NetBeans is an IDE. For Java work, it can help you create projects, edit and navigate source code, run a build, start a program, inspect it with a debugger, and work with version control. It can also support other languages and frameworks through built-in features, project tools, or plugins. Exactly which features appear depends on the NetBeans release, installed plugins, and project type.

> NetBeans is the tool in which you work. Java is a programming language. The JDK is the toolkit used to compile and run Java programs. These are related, but they are not the same thing.

## The pieces in a Java workflow

Here is the basic path from code to a running program:

```text
You write Java source code
        ↓
NetBeans helps edit, organize, build, and debug the project
        ↓
The project's build tool (often Maven or Gradle) compiles and packages it
        ↓
The JDK provides Java tools and a runtime for the application
        ↓
The program runs and produces output
```

For example, a source file might contain:

```java
public class HelloNetBeans {
    public static void main(String[] args) {
        System.out.println("Hello from my first Java project!");
    }
}
```

NetBeans can help you create the project and run it. The Java compiler checks the source, and the Java runtime executes the compiled program. If the program prints the sentence, that confirms the basic toolchain is connected correctly.

## A project is more than one file

A project is a folder and a set of instructions that describe how an application is built. A small Maven Java project might look like this:

```text
hello-app/
├── pom.xml
└── src/
    └── main/
        └── java/
            └── example/
                └── HelloNetBeans.java
```

`pom.xml` is Maven's project configuration. `src/main/java` holds application source code. Larger projects can also have tests, resources, libraries, generated output, and configuration files. NetBeans reads the project structure and provides actions appropriate to it.

Some projects use Gradle and have a `build.gradle` or `build.gradle.kts` file. Older Java projects may use Ant. NetBeans can open different project types, but the build file is usually the authoritative description of how that project is built. The IDE does not replace the build tool.

## What NetBeans can help you do

- **Edit:** syntax highlighting, code completion, formatting, and diagnostics.
- **Navigate:** jump to a class or method, find usages, and inspect project files.
- **Build and run:** call the configured build tool and show its output.
- **Debug:** pause execution at a breakpoint and inspect variables.
- **Test:** run automated tests and review failures.
- **Collaborate:** work with Git and remote hosting workflows.
- **Extend:** add plugins or configure tools when the project needs them.

Not every project exposes every feature in the same way. A Maven project, a Swing desktop app, and a web project have different actions and requirements.

## IDE workflow versus command-line workflow

The same project can often be used from NetBeans and a terminal. For example, a Maven project may be built from its project directory with:

```bash
mvn test
```

The NetBeans UI may provide a **Test** action that runs the same Maven test phase. The terminal is useful for automation and for understanding the exact build command; the IDE is useful for navigation, editing, and debugging. Learning both makes troubleshooting easier.

If an IDE action fails, look in the output window for the command or error. Then try the equivalent build command in a terminal. If both fail, the issue is likely in the project, JDK, dependency, or configuration rather than only the UI.

## Beginner setup map

You will prepare the tools in the next chapters. In general:

1. Choose a supported NetBeans release.
2. Install a JDK supported by that release and suitable for your projects.
3. Install and launch NetBeans.
4. Create a small project and run it.
5. Learn the editor, project view, build output, and debugger.

Version compatibility matters. The Java version NetBeans itself uses to start is not necessarily the same as the Java version your project targets. Later chapters explain that distinction.

## Common beginner misunderstandings

### “NetBeans is Java.”

No. NetBeans is an IDE. Java is a language and platform. You can edit Java without NetBeans, and NetBeans can work with languages beyond Java.

### “If the editor has no red underline, the app is correct.”

No. Editor diagnostics catch only some problems. Build the project, run it, and write tests. A program can compile and still behave incorrectly.

### “The IDE owns the project.”

The project files are the durable source of truth. You should be able to build a well-configured project from the command line or another IDE. Avoid relying on personal IDE settings for essential build behavior.

### “I should install every plugin and tool now.”

Start with the JDK, NetBeans, and one project type. Add a tool when a real project needs it. Fewer moving pieces make early errors easier to understand.

## Practice: identify the parts

For the example `HelloNetBeans` program, identify:

1. The editor/IDE.
2. The source language.
3. One toolchain component that compiles the program.
4. What should happen when the program runs.

### Answers

1. NetBeans is the IDE.
2. The source language is Java.
3. The Java compiler from the JDK compiles Java source; the project's build tool may invoke it.
4. The program prints `Hello from my first Java project!` to standard output.

## Exercises and answers

1. **A teammate says, “I installed NetBeans, so Java must be installed too.” Is that always true?**  
   **Answer:** No. The IDE and JDK are separate requirements unless a particular installer explicitly bundles a runtime. Check the release's official installation notes and verify the JDK separately.

2. **Why should the project build file be committed to version control?**  
   **Answer:** It describes dependencies, plugins, and build behavior so teammates and automation can reproduce the build. Personal editor preferences usually do not replace it.

3. **A project builds in NetBeans but not in CI. What should you compare first?**  
   **Answer:** Compare the JDK version, build command, project configuration, environment variables, and dependency availability. Try the same build command locally in a terminal.

4. **Should you choose an IDE before deciding what language or project you want to learn?**  
   **Answer:** You can explore an IDE first, but a project goal helps you choose the required JDK, plugins, and workflow. For this course, Java is the main learning path.

## Challenge: describe your first workflow

In your own words, explain how a Java file becomes a running program. Then write down one thing NetBeans does and one thing the JDK does.

### Example solution

“I write Java source code in a project. NetBeans helps me edit it and starts the configured build. The compiler checks and compiles the source, and the Java runtime runs the result. NetBeans is the IDE; the JDK supplies Java development tools.”

## Key takeaways

- NetBeans is an IDE; Java is a language; the JDK supplies development tools and runtime components.
- A project includes source code and build configuration, not just a single file.
- Build, run, and test your code; an editor warning-free view is not proof of correctness.
- Learn to use the IDE and the project's actual build tool together.

## Official references

- [Apache NetBeans](https://netbeans.apache.org/)
- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
- [Java documentation](https://docs.oracle.com/en/java/)
