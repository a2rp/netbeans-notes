# Chapter 20: Debugger Watches, Threads, and Evaluation

After you can pause and step through code, the debugger offers deeper tools: watches, call stacks, thread views, and expression evaluation. These help answer focused questions about changing state, concurrency, and object relationships. Use them as observation tools; changing program state from the debugger can hide the original bug.

## 1. Add a watch

A watch evaluates an expression while execution is paused. For example, in a method with `price`, `quantity`, and `discountRate`, watch:

```java
price * quantity * (1 - discountRate)
```

As you step, the value updates with the current variables. A watch is helpful when a value is not a local variable or when you want to compare multiple derived expressions. The expression syntax and whether it can call methods depend on the debugger and current pause state.

Prefer simple, side-effect-free expressions. Calling a method from a watch could mutate state, perform I/O, or be unavailable while the VM is suspended.

## 2. Evaluate an expression

The evaluator can inspect an expression at a pause point. Suppose `items` is a list; evaluating `items.size()` can tell you whether the expected elements were added. Evaluation is scoped to the selected stack frame, so a variable from a different method may not be visible.

Some debuggers allow expressions to change fields or call mutating methods. Avoid doing that when diagnosing a real failure: it changes the evidence and may make the program behave differently. If you experiment, restart the run before drawing conclusions.

## 3. Read a call stack

The call stack shows nested method calls on a thread. A stack like:

```text
CheckoutService.placeOrder
OrderController.submit
HttpHandler.handle
```

means `HttpHandler` called `OrderController`, which called `CheckoutService`, where execution is now paused (display order varies by view). Select frames to inspect the local state at different call sites. A deep stack is not necessarily an error; recursion or framework calls can be normal.

## 4. Understand threads

A process can run multiple threads. The debugger's thread view lets you select a thread and inspect its stack. If a program seems frozen, check whether the main thread is waiting, blocked on a lock, or still doing work. For a thread-safety issue, the same variable may be accessed from several threads; inspect synchronization and ownership rather than assuming one step sequence represents every thread.

Thread scheduling is nondeterministic. A bug may not appear every time, and pausing can change timing. Reproduce it with a test when possible, and use logs or a profiler for behavior that depends on timing.

## 5. Breakpoint conditions and hit counts

Conditional breakpoints pause only when a boolean expression is true. A hit-count condition pauses after a chosen number of visits. These options are useful for loops and callbacks, though labels differ among versions. Example condition:

```java
accountId.equals("A-42")
```

Check for `null` before dereferencing in a condition, or the breakpoint evaluation may itself fail. Remove temporary conditions after debugging.

## 6. Debug with evidence

Keep a short record of the trigger, thread, breakpoint location, and values observed. Confirm any conclusion by fixing the source and reproducing the same scenario. A value changed in the evaluator is not proof that the source code computes it correctly.

## Exercises

### Exercise 1: Derive a value

At a breakpoint, `price = 12`, `quantity = 4`, and `discountRate = 0.25`. What does `price * quantity * (1 - discountRate)` evaluate to?

**Answer:** `12 * 4 * 0.75 = 36`.

### Exercise 2: Wrong frame

You try to watch `customerId`, but it is “not defined.” What should you check?

**Answer:** Confirm the selected stack frame is inside the method where `customerId` is in scope, and that the debugger is paused at a location where it is available.

### Exercise 3: Frozen program

The UI does not respond during debugging. Name two thread-related states to inspect.

**Answer:** Check whether the UI/main thread is blocked waiting for a lock or I/O, and whether it is stuck in a long-running loop or waiting on another thread. Inspect relevant thread stacks and synchronization.

## Challenges

### Challenge 1: Find a bad loop item

Use a conditional breakpoint in a loop over records to pause when an item's ID equals `A-42`. What condition would you use if the variable is named `record`?

**Answer:** `"A-42".equals(record.getId())` avoids a null dereference if `record.getId()` can be null, though `record` itself must be non-null. Adapt to the actual type and method.

### Challenge 2: Compare frames

Pause inside a helper called by a controller. Inspect the helper frame and then the controller frame. Note which parameters and locals are visible in each.

**Answer:** The helper frame shows the helper's locals and parameters; the controller frame shows the controller's locals and parameters at the call. Values and names depend on the project. This demonstrates frame scope rather than a global variable view.

## Key takeaways

- Watches calculate expressions using the current paused state.
- Select the correct stack frame to inspect local variables.
- Multiple threads can make timing and state harder to reason about.
- Keep watch and breakpoint expressions simple and side-effect free.
- Confirm debugger observations by fixing code and reproducing the case.

## Further reading

- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
- [Java concurrency tutorial](https://docs.oracle.com/javase/tutorial/essential/concurrency/)
