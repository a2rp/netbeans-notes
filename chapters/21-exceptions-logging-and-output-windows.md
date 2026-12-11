# Chapter 21: Exceptions, Logging, and Output Windows

Exceptions represent conditions that interrupt the normal flow of a program. Good error handling explains what failed, preserves useful context, and lets the application recover or stop safely. NetBeans' Output window and debugger help you see compiler messages and runtime errors; logging helps when no debugger is attached.

## 1. Read a stack trace

Example:

```text
Exception in thread "main" java.lang.NumberFormatException: For input string: "abc"
    at java.base/java.lang.Integer.parseInt(Integer.java:...)
    at example.App.main(App.java:8)
```

The exception type says parsing failed. The message gives the problematic input. The stack frames show the call path; the first frame in your own code is often the best place to start. Line numbers can shift as code changes, so verify the current source.

## 2. Catch exceptions at the right boundary

Do not catch every exception just to hide it:

```java
try {
    int age = Integer.parseInt(input);
    System.out.println(age);
} catch (NumberFormatException ex) {
    System.out.println("Enter a whole number.");
}
```

This catch handles the specific error the user can correct. A broad `catch (Exception)` can be appropriate at an application boundary for reporting unexpected failures, but it should not silently pretend the operation succeeded.

## 3. Use try-with-resources

Resources such as files or streams should be closed even when an exception occurs. Try-with-resources handles this cleanup:

```java
try (var reader = java.nio.file.Files.newBufferedReader(path)) {
    System.out.println(reader.readLine());
} catch (java.io.IOException ex) {
    System.err.println("Could not read " + path + ": " + ex.getMessage());
}
```

Choose the exception type that matches the operation. Do not catch and ignore an `IOException` if the data is required for the program to continue.

## 4. Add useful logging

For a small learning program, `System.out` may be enough. In a larger application, use the project's logging framework and configure levels. A useful log records what happened and relevant non-secret context:

```java
logger.warn("Could not load profile for userId={}", userId, exception);
```

Never log passwords, access tokens, session cookies, or sensitive personal data. Avoid logging the same exception at every layer; add context at a boundary that can act on it.

## 5. Use the NetBeans Output window

The Output window may show compiler output, build-tool messages, test results, or application console output. Select the relevant tab and read from the first error, including the file and line. Clear or rerun output only after you have captured the message needed to diagnose the problem.

For an uncaught exception, run under the debugger and enable a breakpoint on exception if supported. Pausing at the throw point can reveal the invalid state before the stack unwinds.

## Exercises

### Exercise 1: Find the useful frame

An exception stack has many Java library frames and one frame `InvoiceParser.parse(InvoiceParser.java:42)`. Where should you inspect first?

**Answer:** Inspect line 42 in `InvoiceParser.java` and trace the values passed to the failing library operation.

### Exercise 2: Avoid a silent catch

Why is `catch (Exception ex) { }` dangerous?

**Answer:** It hides failure and lets the program continue as if the operation succeeded. Report or recover deliberately, and catch the narrow exception types you can handle.

### Exercise 3: Protect secrets

Which values should never be written to ordinary application logs?

**Answer:** Passwords, tokens, cookies, private keys, and sensitive personal or financial data. Log a safe identifier or error category instead.

## Challenges

### Challenge 1: Validate numeric input

Write a method that parses an integer and returns a clear message for invalid input.

**Answer:**

```java
static String describeAge(String input) {
    try {
        int age = Integer.parseInt(input);
        if (age < 0) return "Age cannot be negative.";
        return "Age: " + age;
    } catch (NumberFormatException ex) {
        return "Enter a whole number.";
    }
}
```

### Challenge 2: Improve a log message

Replace `logger.error("Failed", ex)` with a message that states the operation and includes safe context.

**Answer:** For example: `logger.error("Failed to import file path={}", fileName, ex);` Ensure `fileName` itself does not contain sensitive information.

## Key takeaways

- Read exception type, message, and the first relevant application frame.
- Catch exceptions only when you can recover or report meaningfully.
- Use try-with-resources for closeable resources.
- Logs need useful context and must exclude secrets.
- The Output window is evidence; capture the first real error before rerunning.

## Further reading

- [Java Exceptions tutorial](https://docs.oracle.com/javase/tutorial/essential/exceptions/)
- [Java Logging APIs](https://docs.oracle.com/en/java/javase/)
- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
