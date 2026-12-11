# Chapter 23: Test Workflows, Coverage, and Quality

One passing test is useful, but a dependable project needs a repeatable test workflow. This chapter builds on JUnit: run focused tests while developing, run the full suite before sharing changes, and use coverage as a guide to untested paths—not as a score to maximize blindly.

## 1. A practical testing loop

1. Run the relevant test before changing code when possible.
2. Make a small change.
3. Run the focused test and inspect failures.
4. Run the full suite and build.
5. Review the diff and commit only the intended change.

For Maven, common commands include `mvn test` and `mvn verify`; for Gradle, `gradlew.bat test` or `gradlew.bat check`. Use the project's wrapper when present. Exact lifecycle behavior depends on build configuration.

## 2. Test layers

- **Unit tests** check a small class or function without external systems.
- **Integration tests** check interactions such as a database connection or HTTP client.
- **End-to-end tests** exercise a larger user flow through the application.

Keep most tests fast and deterministic. Mark tests that need a database, server, network, or special environment so contributors know the setup. Do not make ordinary unit tests depend on a public website.

## 3. Test data and cleanup

Use small, explicit test data that makes the expected result obvious. Avoid shared mutable state between tests. If a test creates files, temporary directories, or records, clean them up even when assertions fail. Use framework lifecycle hooks only when they make setup clearer; excessive shared setup can hide what each test requires.

## 4. Coverage as a navigation aid

Coverage tools report which lines or branches ran during tests. Low coverage can point to important untested behavior, but high coverage does not prove correctness: a test can execute code without asserting a meaningful result. Prioritize risk, boundaries, and failure cases over a target percentage.

If coverage is supported in your project, run it through the configured build plugin and inspect uncovered branches. Availability and UI integration vary by tool and NetBeans version. Do not assume a coverage button exists in every installation.

## 5. Quality checks and flaky tests

Static analysis, formatting, and compiler warnings can catch issues before runtime. Use project-configured checks so local builds and CI agree. A flaky test sometimes passes and sometimes fails with the same code. Common causes include timing assumptions, shared state, random data, timezone dependence, and uncontrolled network calls.

When a test is flaky, capture the failure, identify nondeterminism, and make the test deterministic. Do not simply rerun until it passes and ignore the result.

## Exercises

### Exercise 1: Pick a test layer

You need to verify that a repository class correctly maps a database row. Which layer is likely appropriate?

**Answer:** An integration test, because it verifies interaction with a database or a realistic database substitute. A unit test can also test a pure mapper separately.

### Exercise 2: Interpret coverage

Coverage says every line ran. Does that prove every result is correct?

**Answer:** No. Tests must assert expected behavior; executing a line alone does not validate its output or edge cases.

### Exercise 3: Find flakiness

A test passes locally but fails when run with the full suite. Name one likely cause.

**Answer:** Shared mutable state, order dependence, an uncleaned temporary resource, or a timing assumption. Isolate and rerun the test to find the cause.

## Challenges

### Challenge 1: Design a test matrix

For a `discount(price, rate)` method, list cases for normal, boundary, and invalid inputs.

**Answer:** Example matrix: positive price with zero rate (unchanged total); positive price with typical rate; rate at maximum allowed boundary; zero price; negative price or rate above the allowed maximum (exception or validation result as specified by the contract). Tests should match the documented rules.

### Challenge 2: Make a flaky test deterministic

A test waits 100 ms and then checks whether a background task finished. Suggest a better approach.

**Answer:** Await a `Future`, use a latch/barrier, or poll with a bounded timeout for a specific condition. Avoid arbitrary sleeps; ensure cleanup and a clear timeout failure.

## Key takeaways

- Run focused tests during development and the full suite before sharing.
- Match the test layer to the behavior being checked.
- Coverage highlights execution gaps but does not prove correctness.
- Keep tests independent, deterministic, and explicit about external setup.
- Fix flaky causes instead of rerunning until a pass.

## Further reading

- [JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/)
- [Maven Surefire Plugin](https://maven.apache.org/surefire/maven-surefire-plugin/)
- [Gradle Java testing](https://docs.gradle.org/current/userguide/java_testing.html)
