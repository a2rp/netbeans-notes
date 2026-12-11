# Chapter 32: Jakarta EE and Application Server Workflows

Jakarta EE is a set of specifications for enterprise Java applications, including servlets, dependency injection, persistence, and web services. An application server implements selected specifications and provides runtime services. NetBeans can assist with project creation and server deployment when compatible support is installed, but the build file and server documentation remain the reliable sources of truth.

## 1. Match the platform to the server

Before creating a project, identify the server product/version and the Jakarta EE or MicroProfile level it supports. Then choose matching API dependencies and imports. Modern Jakarta APIs use the `jakarta.*` namespace; older Java EE code commonly uses `javax.*`. Migrating between them requires coordinated dependency and source changes.

Avoid selecting a platform level based only on a wizard default. Check the server's compatibility matrix and the framework's requirements.

## 2. Use a build-managed project

A Maven or Gradle build should declare the platform APIs and package type. Server-provided APIs are commonly marked as provided/compile-only so the WAR does not bundle duplicate container classes. Exact declarations depend on the server and specifications in use.

Keep the project buildable from its wrapper without relying on NetBeans-only libraries. This makes CI and deployment more predictable.

## 3. Register a server in NetBeans

If server support is available, use the server manager to register an existing server installation, set its local domain/instance, and select it in project run settings. Registration does not install or configure the server. Follow the server's own setup guide for credentials, ports, domain creation, and TLS.

If the server integration is missing or incompatible, build the artifact and deploy it with the server's documented CLI or administration console. Do not change project dependencies just to make an outdated plugin recognize a server.

## 4. Deploy and inspect logs

Build a WAR/EAR as required. Deploy to a local development server, inspect server logs, and verify the application URL. Keep server logs separate from NetBeans build output: build output explains compilation, while server logs explain deployment and runtime behavior.

Check for:

- API namespace and version mismatches;
- missing server modules or extensions;
- incorrect context root or deployment descriptor;
- duplicate platform libraries inside the artifact;
- port conflicts, permissions, and environment configuration.

## 5. Configuration and security

Use externalized configuration for environment-specific values. Store credentials in a protected secret store, not in source control. Apply least privilege to database and server accounts. Validate inputs, authorize each protected operation on the server, and avoid exposing stack traces to users.

## Exercises

### Exercise 1: Identify the API namespace

What package prefix do current Jakarta APIs use?

**Answer:** `jakarta.*`; older Java EE APIs often use `javax.*`.

### Exercise 2: Why provided scope?

Why might a servlet API dependency be excluded from a WAR?

**Answer:** The application server supplies the API at runtime; bundling a duplicate can cause class conflicts. Use the server and build tool's documented dependency scope.

### Exercise 3: Where to investigate a deployment failure?

The artifact builds, but deployment fails. Should you first inspect compiler output or server logs?

**Answer:** Server logs, because compilation completed and the failure occurred during deployment. Then inspect artifact metadata/dependencies and compatibility.

## Challenges

### Challenge 1: Create a deployment checklist

Write five checks before deploying a Jakarta web app locally.

**Answer:** Verify server/API compatibility; confirm the intended build profile and artifact type; ensure platform APIs have correct scope; check external configuration and secrets; confirm ports/context root and inspect deployment logs.

### Challenge 2: Compare IDE and CLI deployment

Build a WAR in NetBeans and from the wrapper, then compare artifact names and contents.

**Answer:** Both should produce equivalent build outputs when using the same JDK, profiles, and configuration. If not, compare IDE-injected settings, environment variables, and active build profiles.

## Key takeaways

- Match Jakarta API level, namespace, and server capabilities.
- Keep platform dependencies managed by the build system.
- IDE integration is optional; server CLI deployment is a valid workflow.
- Build output and server logs answer different questions.
- Keep configuration and credentials out of source control.

## Further reading

- [Jakarta EE Platform](https://jakarta.ee/specifications/)
- [Jakarta EE Tutorial](https://jakarta.ee/learn/docs/jakartaee-tutorial/current/)
- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
