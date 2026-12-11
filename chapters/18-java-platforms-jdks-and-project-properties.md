# Chapter 18: Java Platforms, JDKs, and Project Properties

NetBeans can work with more than one JDK. Keep three ideas separate: the JDK that runs the IDE, the JDK used by the build tool, and the language/runtime level selected for a project. They may be the same installation, but they do not have to be.

## 1. JDK and Java release are related but different

A JDK contains the Java runtime tools and compiler. A project release setting controls which language features and platform APIs the compiler should allow. A newer JDK can often compile for an earlier release, but not every project/plugin combination supports every pairing. A project configured for a newer release cannot be compiled by an older compiler.

Check versions from the terminal:

```text
java -version
javac -version
```

If those commands show unexpected versions, inspect `PATH`, `JAVA_HOME`, the IDE's registered Java platforms, and the build tool's selected JDK. The IDE's About screen reports the runtime used by the IDE itself.

## 2. Register or choose a platform

NetBeans' Java Platform Manager (menu names can vary) lets you register installed JDKs. Project Properties then let you select a Java platform or source/release level when supported by the build system. Registering a JDK does not install it; install and verify the JDK separately first.

For Maven, project release is normally configured in the POM. For Gradle, it may be configured through a Java toolchain. For Ant, it can be set in project properties or build targets. Prefer the build file as the shared source of truth and use IDE settings consistently with it.

## 3. Example: set a release deliberately

Maven example:

```xml
<properties>
  <maven.compiler.release>17</maven.compiler.release>
</properties>
```

Gradle example:

```groovy
java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(17)
    }
}
```

These examples choose Java 17 for illustration. Choose the release your application supports, and check the selected build plugin's official documentation if configuration syntax differs. Do not set an old source level only to silence an error without checking the APIs your code uses.

## 4. Diagnose version mismatch

Typical symptoms include “release version not supported,” syntax errors on newer language features, or “class file has wrong version.” Compare:

1. NetBeans runtime JDK;
2. terminal `java` and `javac`;
3. Maven/Gradle/Ant runtime JDK;
4. project compiler release/toolchain;
5. JDK requirement of plugins and dependencies.

Then align the versions according to the project's support policy. Restart NetBeans after changing environment variables that the running process inherited.

## 5. Avoid local-only configuration

An IDE platform label or path can refer to a JDK installed only on your machine. Commit portable release/toolchain configuration in the build files, and document any required JDK distribution/version. Do not commit personal absolute paths or point teammates to a private JDK directory.

## Exercises

### Exercise 1: Identify the compiler

The IDE runs on JDK 21, but Gradle uses a JDK 17 toolchain and the app targets release 17. Which JDK compiles the project?

**Answer:** The Gradle toolchain JDK 17 compiles it, assuming it is installed/available and the build is configured correctly. The IDE runtime JDK is a separate setting.

### Exercise 2: Find the selected versions

Name two places to inspect when Maven in a terminal uses the wrong Java version.

**Answer:** Check `JAVA_HOME`/`PATH` and run `mvn -version`, which reports Maven's Java runtime. Also inspect NetBeans' project platform and POM release when comparing IDE behavior.

### Exercise 3: Choose a fix

An older JDK cannot compile a project targeting a newer release. Should you lower the release blindly?

**Answer:** No. Determine the project's intended Java compatibility and install/use a supported JDK, or intentionally change the target only after reviewing language/API requirements.

## Challenges

### Challenge 1: Document a project's Java baseline

Inspect a sample project and write down the IDE runtime, build runtime, compiler release, and required JDK. Explain any difference.

**Answer:** There is no universal set of numbers; report the values found in About, `mvn -version`/Gradle diagnostics, and build configuration. A useful result explains which JDK actually compiles the project and why.

### Challenge 2: Make builds consistent

Configure a sample Maven or Gradle project to target a chosen Java release, then verify it from the IDE and wrapper command.

**Answer:** Set the Maven compiler release property or Gradle Java toolchain, synchronize the project, and run a clean wrapper build. Confirm both use the expected JDK and do not rely solely on NetBeans editor highlighting.

## Key takeaways

- IDE runtime, build runtime, and project release are separate settings.
- The compiler must support the target release and APIs.
- Put portable Java requirements in the build definition.
- Compare terminal and IDE versions when builds disagree.
- Registering a JDK in NetBeans does not install or update it.

## Further reading

- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
- [Maven Compiler Plugin: `--release`](https://maven.apache.org/plugins/maven-compiler-plugin/examples/set-compiler-release.html)
- [Gradle Java Toolchains](https://docs.gradle.org/current/userguide/toolchains.html)
