# Chapter 15: Gradle Projects in NetBeans

Gradle is a build automation tool used to compile, test, and package software. A Gradle project describes its build in `build.gradle` or `build.gradle.kts`; the second uses Kotlin DSL. NetBeans can open Gradle projects when the required Gradle support is available. The Gradle files and wrapper—not an IDE-only setting—should define the build teammates use.

## 1. Recognize the project layout

```text
greeting-app/
├── build.gradle
├── settings.gradle
├── gradlew
├── gradlew.bat
└── src/main/java/
```

`settings.gradle` names or includes builds; `build.gradle` configures project tasks and dependencies. The wrapper scripts select the Gradle version for this repository. Generated output normally appears under `build/` and should not be edited by hand.

## 2. A small Java build

This Groovy DSL example shows the basic structure. It is illustrative; select a Java toolchain and plugin versions appropriate for your project.

```groovy
plugins {
    id 'java'
    id 'application'
}

group = 'com.example'
version = '1.0.0'

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}

application {
    mainClass = 'com.example.App'
}
```

The Java plugin adds tasks such as `build` and `test`; the application plugin lets Gradle run a configured main class. A toolchain helps Gradle select a compiler JDK, but that JDK must be installed or available for provisioning.

## 3. Open the project in NetBeans

Choose **File > Open Project** and select the directory containing the Gradle build. Wait for project synchronization and dependency resolution. If the project fails to load, inspect the Gradle output and verify that the selected Gradle version, plugins, and JDK are compatible.

Run the wrapper from the project root to compare IDE results:

```text
gradlew.bat tasks
gradlew.bat test
gradlew.bat build
```

The first command lists tasks. On macOS/Linux, use `./gradlew`. Prefer the checked-in wrapper over a machine-wide Gradle install when it is present.

## 4. Add dependencies

Dependencies are declared in the build script:

```groovy
dependencies {
    testImplementation 'org.junit.jupiter:junit-jupiter:5.11.4'
}

tasks.named('test') {
    useJUnitPlatform()
}
```

This demonstrates dependency scope and test engine configuration. Confirm current versions and compatibility in the dependency's official release information before using it. `testImplementation` makes the dependency available to test compilation and execution, not the application's normal runtime.

After changing a build file, synchronize/reload the Gradle project. If imports remain unresolved, check dependency resolution output, repository access, and whether the dependency actually contains that package.

## 5. Understand tasks and configuration

Gradle runs tasks. `test` runs tests; `build` assembles the project and runs checks on a typical Java plugin build. Tasks can depend on other tasks. You can inspect available tasks with `gradlew.bat tasks` and get detail with `gradlew.bat help --task test`.

Avoid adding custom tasks until you understand the existing lifecycle. Build scripts are executable code: only run builds from sources you trust, and review plugin declarations before adding them.

## 6. Troubleshoot

- **Wrapper cannot start:** check that the wrapper files are present and executable where required.
- **Unsupported Java version:** compare Gradle's runtime JDK with the project toolchain and plugin requirements.
- **Could not resolve dependency:** check repository configuration, coordinates, proxy/network, and version availability.
- **IDE project not synchronized:** reload it and read the first Gradle error in the output.
- **IDE differs from CLI:** compare wrapper version, JDK, environment variables, and active project configuration.

Do not delete Gradle caches as the first debugging step. First capture the exact error and confirm whether the same wrapper command fails outside NetBeans.

## Exercises

### Exercise 1: Pick the wrapper

The repository contains `gradlew.bat`. What command should a Windows user run to execute tests with the checked-in Gradle version?

**Answer:** `gradlew.bat test` from the project directory (or `.\gradlew.bat test` in PowerShell).

### Exercise 2: Scope a test library

Should a library used only by JUnit tests use `implementation` or `testImplementation`?

**Answer:** `testImplementation`, because the library is needed by test code, not the application's main runtime.

### Exercise 3: Find available tasks

Which command lists tasks in the wrapper-based project?

**Answer:** `gradlew.bat tasks` on Windows or `./gradlew tasks` on macOS/Linux.

## Challenges

### Challenge 1: Create a Gradle app

Configure the application plugin and write `App.main` to print `Hello, Gradle`.

**Answer:** With the sample build script above, create `src/main/java/com/example/App.java`:

```java
package com.example;

public class App {
    public static void main(String[] args) {
        System.out.println("Hello, Gradle");
    }
}
```

Run `gradlew.bat run`. The output should include `Hello, Gradle`.

### Challenge 2: Compare IDE and CLI

Make a harmless build-file change, synchronize in NetBeans, then run `gradlew.bat test`. Record whether both report the same failing task if a deliberate test failure is present.

**Answer:** The expected outcome is that both use the repository's wrapper and report the test failure. If they differ, compare the Gradle version, JDK, environment, and command line shown by the IDE.

## Key takeaways

- Gradle build scripts define portable tasks, dependencies, and application settings.
- Use the project's wrapper to match its Gradle version.
- Synchronize after build-file edits and inspect the first resolution error.
- Scope dependencies according to whether main or test code needs them.
- Treat plugins and build scripts as executable code and review their source.

## Further reading

- [Gradle Building Java Projects](https://docs.gradle.org/current/userguide/building_java_projects.html)
- [Gradle Wrapper](https://docs.gradle.org/current/userguide/gradle_wrapper.html)
- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
