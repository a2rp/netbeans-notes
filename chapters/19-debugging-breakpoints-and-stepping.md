# Chapter 19: Debugging, Breakpoints, and Stepping

Debugging lets you pause a running program and inspect what it is doing. Instead of guessing from the final output, you can stop at a line, check variable values, and follow execution one step at a time. NetBeans' debugger controls vary slightly by version and language plugin, but the core ideas are the same.

## 1. Start the debugger

Open a Java project, place the caret in the application, and choose **Debug Project**. The IDE builds and launches the configured main class. If the program exits immediately, add a breakpoint on a line that will execute or use a test with a reproducible input.

Example:

```java
public static int addTax(int subtotal, int tax) {
    int total = subtotal + tax; // set a breakpoint here
    return total;
}
```

When execution reaches a breakpoint, the debugger pauses before or at that statement according to the debugger's line semantics. Inspect the local variables and call stack.

## 2. Set useful breakpoints

Click beside a source line or use the editor's breakpoint action. A breakpoint should be on an executable line. The gutter marker indicates its presence. Toggle or remove it when no longer useful.

Conditional breakpoints pause only when a condition is true, useful inside loops. For example, stop when `index == 50` rather than pausing fifty times. Conditions must be valid for the selected language/runtime. Logpoint support and breakpoint options vary by debugger version.

Use breakpoints to answer a question, such as “What value first becomes incorrect?” Avoid leaving many stale breakpoints that make later sessions confusing.

## 3. Step through code

- **Continue/Resume:** run until the next breakpoint or program end.
- **Step Over:** execute the current line without entering a called method.
- **Step Into:** enter the method being called.
- **Step Out:** finish the current method and return to its caller.

If the current line is `int result = multiply(a, b);`, Step Into enters `multiply`; Step Over runs the call and pauses on the next line in the current method. Use Step Into when you need to inspect the method, not just its result.

## 4. Inspect variables and the call stack

The Variables window shows local variables and fields at the pause point. The call stack shows how execution reached the current method. Select a caller frame to inspect its context where supported.

For example, if `total` is unexpectedly 0, check the values of `subtotal` and `tax` before the addition. Then move one step at a time to find the first point where the values differ from expectation.

Do not edit variable values in the debugger as a permanent fix. If you use “set value” to test a hypothesis, discard the experiment and correct the source after confirming the cause.

## 5. Debug a reproducible problem

1. Record the input that triggers the problem.
2. Confirm the project builds and the problem can be reproduced.
3. Place a breakpoint before the suspected calculation.
4. Step through and compare actual values with expected values.
5. Fix the source, rerun the same case, then run the broader tests.

This workflow is more reliable than adding print statements everywhere. Logging is still useful for issues that happen outside an interactive debugging session.

## Exercises

### Exercise 1: Choose a stepping action

You are on a line that calls a long helper method. You only want the returned value and do not want to inspect its internals. Which action?

**Answer:** Step Over.

### Exercise 2: Loop breakpoint

A loop runs 500 times, but the error appears near item 320. What breakpoint feature can reduce repeated pauses?

**Answer:** Use a conditional breakpoint such as `index == 320` if the debugger supports it, or set a one-time breakpoint after the relevant condition.

### Exercise 3: Find the first wrong value

The final result is wrong. What should you compare while stepping?

**Answer:** Compare expected and actual values at each intermediate statement, starting before the result first becomes incorrect. The earliest divergence usually points closest to the cause.

## Challenges

### Challenge 1: Debug a bug

Run this code and explain the unexpected output:

```java
int sum = 0;
for (int i = 1; i < 4; i++) {
    sum += i;
}
System.out.println(sum);
```

**Answer:** It prints `6` because the loop includes 1, 2, and 3. If the expected sum included 4, the condition should be `i <= 4`; the current code is not wrong unless that was the requirement.

### Challenge 2: Trace a call

Set breakpoints in a method that calls a helper. Use Step Into, Step Out, and Step Over once each, and write what source location each action reaches.

**Answer:** Step Into enters the helper; Step Out runs to the caller after the helper returns; Step Over executes the call and remains in the caller. Exact pause lines depend on the source and debugger.

## Key takeaways

- Debugging pauses execution so you can inspect state and control flow.
- Place breakpoints on executable lines and use conditions for repetitive code.
- Step Over, Into, and Out answer different questions.
- Find the first incorrect value rather than patching the final output.
- Reproduce the issue again after fixing it and run relevant tests.

## Further reading

- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
- [Apache NetBeans help](https://netbeans.apache.org/front/main/help/)
