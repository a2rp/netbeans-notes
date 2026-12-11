# Chapter 14: Maven Projects in NetBeans

Maven is a Java build tool. It reads project settings from `pom.xml`, downloads declared libraries, compiles source, runs tests, and packages output. NetBeans can open and manage a Maven project, while the POM remains the portable source of build configuration.

## 1. Recognize a Maven project

A simple project often looks like this:

```text
my-app/
├── pom.xml
└── src/
    ├── main/java/
    └── test/java/
```

The standard layout separates application code from test code. Maven's default compiled output is under `target/`; do not edit generated class files there.

## 2. Read the POM

Here is a minimal illustrative POM. Plugin and dependency versions should be chosen to match the project's supported JDK and current maintenance policy.

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
         https://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.example</groupId>
  <artifactId>greeting-app</artifactId>
  <version>1.0.0-SNAPSHOT</version>
  <properties>
    <maven.compiler.release>17</maven.compiler.release>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
  </properties>
</project>
```

`groupId` identifies the organization or namespace, `artifactId` names the project, and `version` identifies the artifact version. The compiler release property asks the compiler to target a particular Java release; the JDK running Maven must be suitable for that choice.

## 3. Open and build it in NetBeans

Use **File > Open Project** and select the directory containing `pom.xml`. NetBeans detects Maven metadata, indexes dependencies, and displays Maven project goals. Allow the initial dependency download to finish. If indexing is still running, code completion may temporarily show incomplete information.

Common actions include build, clean, test, and run. You can also run goals from the project context menu. For a repeatable check outside the IDE, use:

```text
mvn test
```

If the project includes Maven Wrapper files, prefer the wrapper so contributors use the project-selected Maven version:

```text
./mvnw test
```

Windows uses `mvnw.cmd test`. Use a wrapper only when it exists in the repository.

## 4. Add a dependency responsibly

Dependencies belong in the POM, not in an IDE-only library setting. Example structure:

```xml
<dependencies>
  <dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.11.4</version>
    <scope>test</scope>
  </dependency>
</dependencies>
```

This example shows the shape of a test dependency; before adopting versions, check the framework's official compatibility and release information. `test` scope makes it available to tests without bundling it as an application runtime dependency. After editing the POM, reload/reimport the Maven project if NetBeans does not detect the change automatically.

Never copy an arbitrary dependency declaration without checking its source, version, license, and compatibility. Avoid committing credentials or private repository passwords in `pom.xml`.

## 5. Profiles and properties

Maven properties reduce repeated values. Profiles can adjust behavior for a specific environment, but avoid using profiles to hide essential build steps that CI or teammates will not know to activate. Document required profile names and keep environment secrets outside the repository.

## 6. Troubleshoot Maven builds

- **Dependency download fails:** check network/proxy settings and the repository URL; do not delete the whole local Maven cache as a first response.
- **Wrong Java version:** inspect `java -version`, Maven's runtime, and NetBeans' selected project platform.
- **POM parse error:** inspect XML tags and the line reported by Maven.
- **IDE differs from terminal:** compare Maven version, JDK, active profiles, and environment variables.
- **Tests do not run:** confirm test source layout, test framework dependency, and Maven test configuration.

## Exercises

### Exercise 1: Find the source of truth

Where should a dependency be declared so a teammate and CI can reproduce the same build?

**Answer:** In the project's `pom.xml` (or a centrally managed POM), committed to version control. An IDE-only library setting is not portable.

### Exercise 2: Interpret coordinates

For `com.example:weather-client:2.1.0`, identify group, artifact, and version.

**Answer:** Group is `com.example`, artifact is `weather-client`, and version is `2.1.0`.

### Exercise 3: Choose a test command

The repository has `mvnw.cmd`. Which Windows command runs Maven tests with the project wrapper?

**Answer:** `mvnw.cmd test` from the project root (or `.\mvnw.cmd test` in PowerShell).

## Challenges

### Challenge 1: Add a small test

Create a `Message` class with `greeting(String name)` returning `"Hello, " + name`, then add a JUnit test for `"Sam"`.

**Answer:**

```java
package com.example;

public class Message {
    public String greeting(String name) {
        return "Hello, " + name;
    }
}
```

```java
package com.example;

import static org.junit.jupiter.api.Assertions.assertEquals;
import org.junit.jupiter.api.Test;

class MessageTest {
    @Test
    void greetsByName() {
        assertEquals("Hello, Sam", new Message().greeting("Sam"));
    }
}
```

Add a compatible JUnit Jupiter test dependency and a test provider/plugin if the chosen project setup requires one; run `mvn test`.

### Challenge 2: Diagnose a missing dependency

The IDE shows unresolved imports after you add a dependency. Give two checks before changing source imports.

**Answer:** Confirm the dependency coordinates and scope in `pom.xml`, then reload the Maven project and check the Output window for resolution errors. Also verify network/repository access and that the selected dependency actually contains the imported package.

## Key takeaways

- `pom.xml` is the portable Maven build definition.
- Maven standard directories distinguish main and test code.
- Use the Maven Wrapper when the repository provides it.
- Keep versions, scopes, Java release, and environment settings deliberate.
- Compare IDE and terminal JDKs when behavior differs.

## Further reading

- [Maven Getting Started Guide](https://maven.apache.org/guides/getting-started/)
- [Maven POM reference](https://maven.apache.org/pom.html)
- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
