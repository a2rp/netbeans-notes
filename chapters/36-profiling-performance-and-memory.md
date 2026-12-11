# Chapter 36: Profiling, Performance, and Memory

Profiling measures a running application to help identify where time or memory goes. Do not optimize based only on a hunch: first define the slow behavior, reproduce it, measure a baseline, and then compare after one change. NetBeans profiler features and availability depend on the installed release and runtime configuration.

## 1. Measure a repeatable workload

Choose a realistic workload and record its input, duration, and environment. Warm-up can matter for JVM applications because the runtime compiles frequently used code while running. Compare several runs rather than relying on one measurement. Avoid profiling a tiny sample that does not resemble actual use.

## 2. CPU profiling

CPU profiling can show which methods consume time. Look for repeated expensive calls, unnecessary work inside loops, or avoidable I/O. A method with many calls is not automatically the bottleneck; total time and call context matter.

For example, repeatedly parsing the same file inside a loop may be more expensive than a one-time setup. Measure before changing the algorithm or adding caching.

## 3. Memory and allocation profiling

Memory views can reveal frequent object creation, large retained structures, or leaks. A memory leak in Java often means objects remain reachable unintentionally, so the garbage collector cannot reclaim them. Compare heap snapshots after a repeatable workload and inspect references to retained objects.

Do not assume a large heap alone indicates a leak. The JVM may retain memory for reuse. Look at growth over repeated operations and whether objects are still reachable.

## 4. Use the NetBeans profiler when available

Open the profiler action for the project or application and choose CPU, memory, or monitor profiling. Start with sampling or a low-overhead mode if available; instrumentation can affect timing. Follow the UI prompts to attach to the correct JVM. If attach fails, check JDK compatibility, process permissions, and profiler support for the selected runtime.

Always profile a local development or test process, not a production process without authorization and an operational plan.

## 5. Benchmark carefully

Microbenchmarks that measure tiny methods can be misleading due to JIT compilation, dead-code elimination, and warm-up. Use a purpose-built Java benchmark harness for serious microbenchmarking. For application work, measure end-to-end latency and throughput under realistic data and concurrency.

## 6. Change one thing and re-measure

Write down the hypothesis, make one change, run tests, and repeat the same workload. Compare measurements with noise in mind. Keep the change only if it improves the relevant metric without breaking correctness or maintainability.

## Exercises

### Exercise 1: Choose a metric

Users report that a screen opens slowly. Which measurement is more useful: startup latency of that screen or memory use after one minute?

**Answer:** Measure the screen's startup latency first because it directly matches the reported problem. Memory could be relevant if profiling suggests allocation or GC pauses.

### Exercise 2: Leak or normal heap?

The JVM heap stays large after a task completes. Does that alone prove a memory leak?

**Answer:** No. The JVM can retain committed heap for reuse. Check object reachability and growth over repeated workloads.

### Exercise 3: Profiler overhead

Why can instrumentation change measured timings?

**Answer:** Profiling adds work or changes execution behavior, so the measurements may not exactly match an unprofiled run. Use suitable modes and compare consistently.

## Challenges

### Challenge 1: Build a profiling plan

A report export takes 12 seconds. Write a short plan to identify the bottleneck.

**Answer:** Reproduce with a fixed representative dataset, record baseline time, profile CPU and allocations, identify dominant work (database, serialization, file I/O, or computation), change one suspected cause, run correctness tests, and measure again with the same dataset/environment.

### Challenge 2: Investigate retained objects

After each import, memory usage grows. Describe how to test whether the importer retains records unintentionally.

**Answer:** Repeat imports with controlled data, capture heap snapshots after cleanup/GC opportunities, compare retained object counts and reference paths, and verify listeners, caches, or static collections are released. Avoid concluding from heap size alone.

## Key takeaways

- Profile a reproducible workload before optimizing.
- Distinguish CPU time, latency, allocation, and retained memory.
- Profiler overhead and JVM warm-up affect results.
- A large heap is not by itself proof of a leak.
- Make one measured change and preserve correctness with tests.

## Further reading

- [Apache NetBeans documentation](https://netbeans.apache.org/front/main/documentation/)
- [Java Flight Recorder documentation](https://docs.oracle.com/en/java/javase/)
- [JMH benchmark harness](https://openjdk.org/projects/code-tools/jmh/)
