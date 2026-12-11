# Chapter 17: Dependencies, Libraries, and Classpaths

A dependency is code your application uses but does not own. The classpath tells Java and the build tool where compiled classes and libraries can be found. A dependency can be needed while compiling, while running, or only while testing. Correct scope and reproducible versions make a project work across computers.

## 1. Compile-time and runtime

Suppose your source imports a type:

```java
import com.example.json.Parser;
```

The compiler must find `Parser` during compilation. If the program also calls `Parser` after launch, the corresponding library must be available at runtime too. A project may compile successfully and still fail at launch with `NoClassDefFoundError` if runtime dependencies are missing.

Tests often need extra libraries that the application itself does not need. Build tools provide separate scopes/configurations for this reason.

## 2. Prefer a build-managed dependency

For Maven, declare a dependency in `pom.xml`; for Gradle, declare it in the build script. This records coordinates and scope so the IDE, command line, and CI can resolve the same artifact. Example Maven shape:

```xml
<dependency>
  <groupId>com.example</groupId>
  <artifactId>text-utils</artifactId>
  <version>1.2.3</version>
</dependency>
```

Example Gradle shape:

```groovy
dependencies {
    implementation 'com.example:text-utils:1.2.3'
}
```

These coordinates are illustrative. Confirm that an artifact exists and check its official documentation, maintenance status, license, and compatibility before adding it. Do not paste credentials into a build file.

## 3. What a JAR contains

A JAR is a ZIP-format archive commonly containing Java class files and resources. It may also contain metadata such as a manifest. A JAR is not automatically trustworthy because it is downloadable: inspect its source, version, checksum/signature if provided, license, and transitive dependencies.

When a JAR is manually added to an Ant or simple project, ensure the path is reproducible and both compile and runtime configuration include it. Avoid paths like `C:\Users\Name\Downloads\x.jar` in shared settings.

## 4. Dependency conflicts and transitive libraries

Libraries may depend on other libraries. These are transitive dependencies. Two direct dependencies may request different versions of the same transitive library. Maven and Gradle have resolution rules, but a successful resolution does not automatically mean the selected versions are behaviorally compatible.

When a conflict causes errors, inspect the dependency tree (`mvn dependency:tree` or the corresponding Gradle dependency report), identify who requests each version, and update deliberately. Do not add random JARs until the tree is understood.

## 5. NetBeans project libraries and classpath checks

In NetBeans, the project tree and project properties can show libraries and classpath settings. For Maven or Gradle projects, edit the build definition and reload the project. For an Ant project, use its supported library mechanism and ensure the shared Ant build can resolve it.

Useful checks:

- Is the dependency available to the correct source set?
- Is its version pinned or managed by a documented policy?
- Does runtime packaging include it?
- Does a clean command-line build work?
- Is the dependency license compatible with your distribution?

## 6. Keep builds reproducible and safe

Commit build files and wrapper files as appropriate. Do not commit local caches, generated output, private credentials, or machine-specific paths. Use dependency verification, lockfiles, checksum/signature verification, or repository policy where your build supports them. Treat plugins and build extensions like dependencies: they run code during the build.

## Exercises

### Exercise 1: Diagnose a runtime error

Compilation succeeds, but launching reports `ClassNotFoundException: com.example.Parser`. What is a likely issue?

**Answer:** The library containing `Parser` is missing from the runtime classpath or was not packaged. Check dependency runtime scope and launch/packaging configuration.

### Exercise 2: Choose scope

A mocking library is used only from test sources. Should it be an application runtime dependency?

**Answer:** Usually no. Declare it in the build tool's test-only scope/configuration.

### Exercise 3: Make a dependency portable

Your teammate cannot build because the project references a JAR in your Downloads directory. Name a better approach.

**Answer:** Declare the artifact in Maven/Gradle or use a documented repository-managed dependency. If a manual JAR is unavoidable, store it in a controlled project location with license and provenance information, not a personal absolute path.

## Challenges

### Challenge 1: Trace a dependency

Choose one library in a Maven or Gradle project. Record its direct coordinates, scope, and one transitive dependency. Explain how the build reports this tree.

**Answer:** Results depend on the project. Maven's `mvn dependency:tree` displays group/artifact/version and relationships; Gradle's `dependencies` task reports configurations and selected versions. Include the configuration in which the dependency appears.

### Challenge 2: Test a missing runtime library

Temporarily remove a required runtime dependency in a disposable branch and observe whether the failure happens during compile or launch. Restore the declaration and confirm the project works.

**Answer:** If source directly uses the dependency, compilation normally fails when it is absent from compile classpath. If it is present at compile time but absent at runtime, launching can fail with a class-loading error. Restore the correct declaration and run a clean build/test.

## Key takeaways

- Compile and runtime classpaths solve different phases of a program's life.
- Use Maven/Gradle declarations for portable dependency management.
- Check provenance, version, license, scope, and transitive dependencies.
- Diagnose dependency trees before applying exclusions or overrides.
- A clean command-line build is a useful portability test.

## Further reading

- [Maven dependency mechanism](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html)
- [Gradle dependency management](https://docs.gradle.org/current/userguide/dependency_management.html)
- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
