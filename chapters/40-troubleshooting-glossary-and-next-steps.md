# Chapter 40: Troubleshooting, Glossary, and Next Steps

This final chapter provides a repeatable troubleshooting method and a glossary for the tools used throughout the course. When something fails, capture the exact error, identify which layer failed, and change one thing at a time. NetBeans, the build tool, the JDK, dependencies, and external services can each be the source of a problem.

## 1. A practical troubleshooting sequence

1. Reproduce the problem with the smallest reliable steps.
2. Copy the first meaningful error and note the command/action that caused it.
3. Identify the failing layer: editor, compiler, build tool, test, runtime, server, database, or Git.
4. Check the current branch, project root, JDK, and build configuration.
5. Search official documentation for the exact tool/version and message.
6. Change one thing, repeat the same steps, and record the result.
7. If still blocked, make a minimal reproduction and ask for help with safe logs and version details.

Do not post passwords, tokens, private keys, database connection strings with credentials, or personal data in an issue. Redact sensitive information before sharing logs.

## 2. Common symptoms and first checks

| Symptom | First checks |
|---|---|
| Project does not open | Confirm folder contains the expected build file; read project load output; check plugin support |
| Java imports unresolved | Verify JDK, dependencies, project synchronization, and package names |
| Build fails | Read first compiler/build error; compare CLI and IDE JDK/build tool |
| Tests are not found | Check test source directory, framework dependency, and runner configuration |
| App starts but route is 404 | Check server deployment, context path, route, and HTTP method |
| Debugger does not pause | Verify breakpoint is enabled, executable line is reached, and correct process is debugged |
| Git push rejected | Check branch, remote, authentication, and whether remote history changed |
| IDE feels slow | Check indexing, plugins, memory, project size, and profiling evidence before changing settings |

## 3. Back up before resetting

NetBeans user directories contain preferences, caches, and logs. Locate the exact user directory through the IDE's About/settings information before changing it. Back up custom settings first. Do not delete an unfamiliar folder as a generic “fix”; cache resets can require reindexing and may remove useful evidence.

## 4. Glossary

- **Artifact:** A built output such as a JAR, WAR, or ZIP.
- **Breakpoint:** A debugger marker that pauses execution at a code location.
- **Build:** Compilation and other configured steps that produce or verify project output.
- **Classpath:** Locations where Java classes and libraries are resolved.
- **Commit:** A recorded snapshot in local Git history.
- **Dependency:** An external library or module required by a project.
- **EDT:** Swing's Event Dispatch Thread, where UI creation and updates should occur.
- **FXML:** XML format used to describe JavaFX UI structure.
- **JDK:** Java Development Kit with compiler and development tools.
- **JRE/runtime:** Components needed to run Java applications; packaging requirements vary by Java release and app distribution.
- **Maven/Gradle/Ant:** Build tools that declare and run project tasks.
- **Refactoring:** Structure improvement intended to preserve observable behavior.
- **Repository:** A Git database containing project files and history.
- **Runtime exception:** A failure that occurs while a program is executing.
- **Server/container:** Runtime host that handles web application requests and services.
- **Test:** Executable check of expected software behavior.
- **Toolchain:** A selected compiler/JDK and related tools used by a build.
- **Version control:** System for recording and collaborating on source changes.

## 5. Keep learning

Choose one small project and practice the complete loop: create a project, write a test, build, debug, review the diff, commit, and package. Read official documentation for the exact NetBeans, JDK, build tool, and framework versions you use. Learn one ecosystem at a time instead of installing many plugins before you need them.

Useful official starting points:

- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
- [Apache NetBeans help](https://netbeans.apache.org/front/main/help/)
- [Java documentation](https://docs.oracle.com/en/java/)
- [Maven guides](https://maven.apache.org/guides/)
- [Gradle user manual](https://docs.gradle.org/current/userguide/userguide.html)
- [Git book](https://git-scm.com/book/en/v2)

## Exercises

### Exercise 1: Find the failing layer

The code compiles, tests pass, but the app cannot connect to a local database. Which layer should you investigate first?

**Answer:** Runtime database configuration and service availability: confirm database process, JDBC URL, driver/runtime dependency, credentials source, and network access. The compiler is already past its phase.

### Exercise 2: Share a safe error report

What information is useful when asking for help with a build failure?

**Answer:** NetBeans/JDK/build-tool versions, exact command/action, first meaningful error, relevant build configuration, and reproduction steps—after redacting secrets and personal data.

### Exercise 3: Explain a commit

Does committing a file automatically make it appear on GitHub?

**Answer:** No. A commit records local history. Push the commit to the correct remote branch to publish it.

## Challenges

### Challenge 1: Diagnose a broken project

Take a project that fails to open or build. Follow the seven-step troubleshooting sequence and write a short incident note with cause and fix.

**Answer:** Results depend on the project. A complete note includes the exact symptom, versions, first error, layer, one change made, verification command, and the outcome. Keep secrets redacted.

### Challenge 2: Demonstrate the full learning loop

Add one feature to the Reading List capstone, test it, debug a deliberately introduced issue, inspect the Git diff, commit it, and build a release artifact.

**Answer:** A valid submission shows a focused feature and test, a reproducible debugger observation, a clean diff, a descriptive commit, and a successful wrapper build. Record the artifact path and any remaining limitations.

## Final checklist

- [ ] I can create/open a Java project and identify its build tool.
- [ ] I can select and verify a JDK and project release.
- [ ] I can edit, search, refactor, build, and run code in NetBeans.
- [ ] I can set breakpoints, inspect values, and read stack traces.
- [ ] I can write tests and diagnose failures.
- [ ] I can use Git branches, commits, diffs, and pushes safely.
- [ ] I can connect to a database without committing credentials.
- [ ] I can package a project and explain its runtime requirements.
- [ ] I can find the first meaningful error and share a safe reproduction.

## Final challenge answer

For a new feature, the reliable workflow is: create a focused branch, write or update a test, implement a small change, run focused tests, run the full build, inspect the diff for unintended changes/secrets, commit with a clear message, push, and open a review if collaborating. After deployment, verify the behavior in the target environment and record any follow-up work.
