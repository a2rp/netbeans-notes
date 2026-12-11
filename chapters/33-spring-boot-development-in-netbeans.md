# Chapter 33: Spring Boot Development in NetBeans

Spring Boot helps create stand-alone Spring applications with sensible defaults and embedded servers. NetBeans can open the Maven or Gradle project, edit code, and run its build. Dedicated Spring tooling may be available through plugins; confirm compatibility with your NetBeans release before relying on wizard-specific steps.

## 1. Create or obtain a project

Use the official Spring Initializr (`start.spring.io`) or Spring's current guide to generate a project. Choose the build tool, Java version, and only the starter dependencies you need. Download the project, extract it, and open its root folder in NetBeans. The generated build files are the authoritative configuration.

A typical application entry point looks like:

```java
@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

The annotation enables common Boot configuration and component scanning. Keep the main class in a top-level package so it can scan application components below it.

## 2. Add a simple REST endpoint

With the web starter in the build, a controller can return a response:

```java
@RestController
class GreetingController {
    @GetMapping("/greeting")
    Greeting greeting(@RequestParam(defaultValue = "friend") String name) {
        return new Greeting("Hello, " + name);
    }
}

record Greeting(String message) { }
```

Spring serializes the record as JSON when the web configuration supports it. Treat request values as untrusted, validate as needed, and return appropriate status codes for errors. Do not expose secrets or internal stack traces in responses.

## 3. Run and test

Use the Maven or Gradle wrapper from the project root. Common patterns are `./mvnw spring-boot:run` or `gradlew.bat bootRun`, depending on the generated project and configured plugin. NetBeans can run the main class or configured build task. Read the Output window for the actual command and startup error.

Add tests with the generated test setup. Use `@SpringBootTest` for broad application context tests, and smaller focused tests for plain business logic. Integration tests that start a server/database are slower; label and configure them clearly.

## 4. Configuration and profiles

Application settings often live in `application.properties` or `application.yml`. Profiles can supply environment-specific behavior, but secrets should be injected from environment or a secret manager rather than committed. Example non-secret setting:

```properties
server.port=8081
```

Do not commit production passwords, signing keys, or tokens. Verify which profile is active before running against a real service.

## 5. Debug in the IDE

Set a breakpoint in the controller or service and run under the debugger. Send a repeatable HTTP request, inspect bound parameters and service calls, and check the stack. If a breakpoint is not hit, verify the app port, URL, route, and that the IDE launched the expected module/build.

## 6. Troubleshoot

- **Port already in use:** stop the other app or use a different local port.
- **Bean not found:** check component scan package and configuration.
- **Dependency mismatch:** use the generated wrapper and inspect the dependency tree.
- **Startup failure:** read the first root-cause exception, not only the shutdown summary.
- **Endpoint returns 404:** verify controller annotations, route, HTTP method, and active module.

## Exercises

### Exercise 1: Pick the right test

You want to test a pure price calculation with no Spring context. Should you use a full `@SpringBootTest`?

**Answer:** Usually no. Use a small unit test for the calculation; reserve full context tests for wiring or application integration behavior.

### Exercise 2: Protect configuration

Where should a production database password come from?

**Answer:** A protected runtime secret source or secret manager, injected into the application environment—not a committed properties file.

### Exercise 3: Endpoint returns 404

Name two checks before rewriting the controller.

**Answer:** Check the URL/context path and HTTP method, then verify the app started with the expected module/profile and the controller is component-scanned.

## Challenges

### Challenge 1: Add a greeting test

Test the controller or greeting logic for a provided name.

**Answer:** A focused test can assert the service/record output without starting the server. For an HTTP integration test, use the project's supported Spring test client and assert status and JSON response. Exact test annotations depend on generated Spring version.

### Challenge 2: Create safe local configuration

Configure a different local port and a placeholder for a database URL while keeping credentials out of Git.

**Answer:** Commit a safe non-secret default such as `server.port=8081`; read the database URL/password from environment variables or a local ignored file. Document required variable names in README without real values.

## Key takeaways

- Generate Spring Boot projects from official current tooling and open the build root.
- Build files and wrappers keep dependencies and tasks portable.
- Test business logic separately from full application context wiring.
- Externalize secrets and check the active profile.
- Use breakpoints and server logs together to diagnose HTTP behavior.

## Further reading

- [Spring Guides](https://spring.io/guides)
- [Building a RESTful Web Service](https://spring.io/guides/gs/rest-service)
- [Apache NetBeans Plugin Portal](https://plugins.netbeans.apache.org/)
