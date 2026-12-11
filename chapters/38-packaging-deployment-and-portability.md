# Chapter 38: Packaging, Deployment, and Portability

Packaging creates an artifact that can be run or deployed. A desktop application might be distributed as a JAR or a platform-specific installer; a web application may be packaged as a WAR. The right format depends on runtime requirements, dependencies, operating systems, and the audience.

## 1. Know the artifact

Maven often writes artifacts to `target/`; Gradle often uses `build/libs/`; Ant projects define their own output. The build file controls packaging. Inspect the artifact contents and manifest rather than assuming a JAR is self-contained. Some JARs need dependencies on the classpath; executable packaging may require a plugin or custom runtime image.

## 2. Build repeatably

Use the project wrapper and documented task. Build from a clean checkout to detect missing local files and IDE-only configuration. Record the JDK, build command, artifact name, and checksum for release workflows.

```text
./mvnw clean package
```

Use the equivalent wrapper task for Gradle or the documented Ant target. Do not commit generated artifacts unless the repository intentionally distributes them from source control.

## 3. Runtime dependencies

Verify whether the target machine needs a JRE/JDK, application server, native library, or configuration file. Include dependencies in the supported packaging format or document the required runtime. Platform-specific applications should be tested on each supported OS and architecture.

## 4. Configuration and data

Keep environment-specific configuration outside the artifact when possible. Never package development credentials. Provide a safe sample configuration and startup instructions. Plan where logs, caches, and user data live; do not write mutable data into a read-only install directory.

## 5. Deployment checks

Before deployment, verify artifact version, target environment, API/runtime compatibility, database migrations, and rollback plan. For server applications, test the same artifact in a staging-like environment. For desktop apps, test installation, launch, update, and uninstall from a clean machine account.

## 6. Reproducibility and provenance

Use version control tags or release metadata to associate artifacts with source commits. Publish checksums and signatures where required by the project. Keep build logs and dependency versions. A release is easier to trust when another developer can recreate it using documented steps.

## Exercises

### Exercise 1: Find the output

Where should you look for a Maven package artifact by default?

**Answer:** In the project's `target/` directory, unless the build configuration changes it.

### Exercise 2: Is the JAR self-contained?

What should you check before giving someone a generated JAR?

**Answer:** Inspect its manifest and contents, determine runtime dependencies, and test launch on a clean machine or document required classpath/runtime setup.

### Exercise 3: Development secrets

Should a local database password be embedded in a distributable artifact?

**Answer:** No. Supply credentials through a secure runtime configuration mechanism.

## Challenges

### Challenge 1: Write release instructions

Document the clean build command, artifact location, required runtime, and how to launch a sample application.

**Answer:** The exact commands depend on Maven/Gradle/Ant. Include the wrapper command, resulting filename/path, Java requirement, configuration variables, and a launch command tested from a clean checkout.

### Challenge 2: Test portability

Build your project in a fresh clone or clean environment and list missing assumptions you discover.

**Answer:** Common hidden assumptions include a locally installed JAR, absolute file path, uncommitted config, undocumented JDK, missing environment variable, or local server. Add reproducible configuration/docs and rerun the clean build.

## Key takeaways

- Know what the artifact contains and what runtime it needs.
- Build from a clean checkout with the project wrapper.
- Keep secrets and mutable user data outside the package.
- Test deployment or installation in a clean environment.
- Tie released artifacts to a source commit and document provenance.

## Further reading

- [Maven Packaging](https://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html)
- [Gradle Java application plugin](https://docs.gradle.org/current/userguide/application_plugin.html)
- [Java `jpackage` tool](https://docs.oracle.com/en/java/javase/)
