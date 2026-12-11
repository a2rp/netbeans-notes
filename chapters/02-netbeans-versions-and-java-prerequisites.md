# Chapter 02: NetBeans Versions and Java Prerequisites

## Why versions matter

NetBeans is released in versions, and each release supports a defined set of Java Development Kit (JDK) versions for running the IDE. Your project can also use a Java version that differs from the JDK used to start NetBeans. Before installing anything, identify these separately:

1. **IDE release:** the NetBeans version you plan to install.
2. **IDE runtime JDK:** the JDK used to launch the NetBeans application.
3. **Project JDK/platform:** the Java tools NetBeans uses to compile and run a particular project.
4. **Project language target:** the Java language/API level the project is intended to support.

These may be the same JDK, especially on a beginner's computer, but they do not have to be. A project can target an older Java release while the IDE itself runs on a newer supported JDK.

## Check the official compatibility page first

For each NetBeans release, Apache lists supported runtime JDK versions and installation notes. At the time these notes were prepared, the NetBeans 32 release page lists JDK 21, 25, and 27 as supported runtimes. This list changes over time; use the release page for the version you actually download rather than treating this chapter as a permanent compatibility table.

The official page also explains a crucial point: the JDK NetBeans uses to run does not dictate the JDK range your projects may use. The project still needs a compatible installed Java platform and build configuration.

## JDK and JRE vocabulary

- **JDK:** Java Development Kit. It includes development tools such as `javac`, plus a runtime for Java applications.
- **JRE:** Java Runtime Environment. Historically this referred to a runtime-only distribution. Modern Java distributions commonly deliver a JDK, and the exact packaging depends on vendor and release.
- **JVM:** Java Virtual Machine. It executes Java bytecode.
- **Java platform:** A JDK installation registered with the IDE or build tool for compiling/running a project.

For this course, install a JDK, not only a runtime-only package. The IDE and build tools need compiler and development tooling.

## Choose a sensible combination

For a first exercise, use a JDK that the chosen NetBeans release officially supports and use the same JDK for your first project. This reduces configuration variables. Later, add a second JDK when a project or course requires another version.

For team or work projects, do not choose versions by personal preference alone. Check:

- the project's `pom.xml`, Gradle files, or documented build command;
- the minimum Java version required by dependencies and frameworks;
- the runtime version used in CI and deployment;
- the NetBeans release's supported runtime JDK range.

Consistency between a developer machine, continuous integration, and production avoids “works on my computer” surprises.

## Inspect Java from the terminal

After installing a JDK, open a **new** terminal and run:

```powershell
java -version
javac -version
where.exe java
where.exe javac
```

`java -version` reports the Java runtime found through the current command search path. `javac -version` checks that the compiler tool is available. `where.exe` shows which executable Windows resolves first.

Example output might look like:

```text
java version "21.0.x" ...
javac 21.0.x
C:\Program Files\Java\jdk-21\bin\java.exe
```

The exact wording and version format differ by vendor and release. The important check is that both commands run and point to the JDK you intend to use. If `javac` is “not recognized,” the terminal may not be using the JDK's `bin` directory or the JDK may not be installed correctly.

## Environment variables and paths

`PATH` is a list of folders the operating system searches for commands. `JAVA_HOME` is commonly used by build tools to locate a JDK. They are related but not interchangeable: setting `JAVA_HOME` alone does not always make `java` or `javac` available in the terminal.

In PowerShell, inspect them with:

```powershell
$env:JAVA_HOME
$env:PATH -split ';' | Select-Object -First 10
```

If `JAVA_HOME` is empty, a project may still build if the IDE or build tool has a configured JDK. If `java` points to an unexpected version, check the order of JDK entries in `PATH`. Avoid copying a path from another person's machine; your installation folder may differ.

## A simple selection checklist

Before the next chapter, write down:

```text
NetBeans release I plan to use: __________________
Officially supported runtime JDKs: _______________
JDK installed for this course: ___________________
java -version result: ____________________________
javac -version result: ___________________________
```

Do not install multiple JDKs merely because a tutorial mentions them. Add one only when a project requires it. If you do install multiple versions, document which one belongs to each project.

## Common version mistakes

### “The latest JDK always works with every NetBeans release.”

Not necessarily. Check the release notes and supported runtime list. A JDK can be newer than the IDE has been tested to run on.

### “NetBeans runtime JDK equals my project's target.”

Not necessarily. The IDE can run on one supported JDK while the project uses another installed JDK or targets a different release.

### “`java -version` proves the compiler is installed.”

No. Check `javac -version` too. A machine can resolve a runtime executable while its compiler is unavailable or belongs to another installation.

### “I changed PATH, but the terminal still shows the old JDK.”

Existing terminal processes may retain old environment values. Open a new terminal and inspect `where.exe java` again. Also check whether an earlier `PATH` entry points to a different Java installation.

## Exercises and answers

1. **What are the four Java/NetBeans version choices to keep distinct?**  
   **Answer:** NetBeans release, IDE runtime JDK, project JDK/platform, and project Java language/API target.

2. **You can run `java`, but `javac` is missing. Can you assume a complete development setup?**  
   **Answer:** No. The compiler may be missing from the resolved installation or unavailable on `PATH`. Locate and configure a JDK before building Java projects.

3. **Where should you confirm which JDK can run a specific NetBeans release?**  
   **Answer:** On the official Apache download/release page for that exact NetBeans version.

4. **Your application must deploy on Java 17, but your supported NetBeans runtime is newer. Is that automatically impossible?**  
   **Answer:** No. The IDE runtime and project target are separate. Configure a compatible project JDK/build target and verify the project's dependencies and deployment runtime support it.

## Challenge: diagnose a version mismatch

You installed a JDK, but NetBeans reports that the project cannot be built because the required Java platform is unavailable. Write a short troubleshooting plan.

### Example solution

1. Run `java -version`, `javac -version`, and `where.exe javac` in a new terminal.
2. Confirm the installed JDK version matches the project's required range.
3. Check the project build file for source/target or toolchain settings.
4. Register the installed JDK as a Java platform in NetBeans if the project wizard or project properties require it.
5. Reopen the project and run its documented build command from the terminal to separate build configuration problems from IDE registration problems.

## Key takeaways

- Check JDK compatibility against the exact NetBeans release page.
- Separate the IDE runtime JDK from a project's JDK and target release.
- Verify both `java` and `javac`; inspect the resolved paths.
- Keep developer, CI, and deployment versions aligned with the project requirements.

## Official references

- [Apache NetBeans release and download pages](https://netbeans.apache.org/front/main/download/)
- [Apache NetBeans 32 runtime requirements](https://netbeans.apache.org/front/main/download/nb32/index.html)
- [Java documentation](https://docs.oracle.com/en/java/)
