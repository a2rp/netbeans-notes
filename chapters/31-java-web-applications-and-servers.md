# Chapter 31: Java Web Applications and Servers

A Java web application receives HTTP requests and returns responses. It runs inside a servlet container or application server. NetBeans can edit the project, run its build, and—when a compatible server integration is installed—deploy or debug it. Web framework and server support depends on the selected NetBeans release, plugins, build system, and server version; verify those compatibility details before choosing a tutorial.

## 1. Request and response basics

A browser sends an HTTP request to a URL. The server routes it to application code, which returns a response such as HTML or JSON. A servlet is a Java component that handles requests in a servlet container. Current Jakarta-based applications use the `jakarta.*` package namespace; older Java EE applications use `javax.*`. These namespaces are not interchangeable, so match API imports and server generation.

An illustrative servlet shape (the exact API dependency and server must match):

```java
@WebServlet("/hello")
public class HelloServlet extends HttpServlet {
    @Override
    protected void doGet(HttpServletRequest request,
                         HttpServletResponse response) throws IOException {
        response.setContentType("text/plain;charset=UTF-8");
        response.getWriter().println("Hello from a servlet");
    }
}
```

Production applications should escape untrusted data before rendering HTML, validate inputs, and use appropriate security controls.

## 2. Project packaging and server

Traditional servlet web apps are often packaged as a WAR. Maven/Gradle build files describe APIs and plugins. The servlet API is usually provided by the server at runtime, so build configuration often marks it as provided/compile-only rather than bundling a duplicate copy. Follow the chosen server and framework's documentation.

NetBeans' **Services** window or server manager may let you register a local server. If the server does not appear, check whether a compatible integration plugin is installed and supported. You can still build and deploy from the server's own tools or command line.

## 3. Run and debug locally

Build the application, start a compatible server, deploy the artifact, and open the local URL. If the build system has a server plugin, use its documented run/deploy task. In NetBeans, select the configured server in project run settings when supported.

Set breakpoints in request handling code and send a repeatable request. Inspect request parameters, headers, and route mapping without logging credentials or personal data. Always distinguish development server settings from production deployment settings.

## 4. Configuration and security basics

Keep environment-specific settings outside source when practical. Validate all inputs on the server; browser-side validation is only a convenience. Use parameterized database queries, encode output for its context, protect state-changing requests against CSRF where applicable, and use secure transport in production. Never commit secrets or trust client-provided roles/identities.

## 5. Common failures

- **404:** check context path, route mapping, deployment status, and URL.
- **Class not found:** check package namespace, dependency scope, artifact contents, and server API version.
- **Port already in use:** stop the other process or configure a different local port.
- **Deployment rejected:** inspect server logs and ensure the WAR targets a supported API level.
- **Works from IDE only:** compare the built artifact and server configuration; check for IDE-only dependencies or local paths.

## Exercises

### Exercise 1: Explain the server role

What does a servlet container provide to a servlet application?

**Answer:** It manages servlet lifecycle and dispatches HTTP requests/responses, along with other services defined by the supported platform.

### Exercise 2: Namespace mismatch

A project imports `javax.servlet.*`, but the selected server expects a newer Jakarta API. What should you verify?

**Answer:** Verify the intended platform and versions of the servlet API dependency and server. Migrate imports and configuration together if moving to Jakarta; do not mix namespaces blindly.

### Exercise 3: Diagnose a 404

Name three things to check when `/hello` returns 404.

**Answer:** Confirm deployment succeeded, verify the context root/base URL, and check servlet/controller route mapping and HTTP method.

## Challenges

### Challenge 1: Build a request checklist

For a `GET /hello?name=Ada` endpoint, list what you should validate and what response it should return.

**Answer:** Treat `name` as untrusted input, handle missing/empty values, encode it before HTML output (or return plain text/JSON safely), set a correct content type, and return a clear response. Do not trust or echo raw input into HTML.

### Challenge 2: Debug a failed deploy

A WAR builds but the server rejects deployment. Write an ordered diagnosis plan.

**Answer:** Read the server's first deployment error; verify server/API compatibility, inspect WAR contents and dependency scopes, confirm context/configuration, and deploy the same artifact with the server's CLI if possible. Fix one cause and redeploy.

## Key takeaways

- A servlet container routes HTTP requests and hosts web components.
- Match `javax.*` or `jakarta.*` APIs with the server generation.
- Use build-managed dependencies and repeatable deployment artifacts.
- Treat all requests as untrusted; protect secrets and encode output.
- IDE server integration depends on compatible plugins and versions.

## Further reading

- [Jakarta EE Tutorial](https://jakarta.ee/learn/docs/jakartaee-tutorial/current/)
- [Jakarta Servlet specification](https://jakarta.ee/specifications/servlet/)
- [Apache NetBeans web application tutorial](https://netbeans.apache.org/tutorial/main/kb/docs/web/quickstart-webapps/) (older tutorial; verify versions before following its setup steps)
