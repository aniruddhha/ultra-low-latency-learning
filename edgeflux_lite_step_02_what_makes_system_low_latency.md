# Step 2: What Makes a System Low Latency?

## 1. Learning Goal

By the end of this step, you should understand what makes a software system low latency and why latency is not controlled by one trick.

You will learn that low latency comes from many small design decisions working together.

This step continues our foundation for **EdgeFlux-Lite**, the Rust-based ultra-low-latency event pipeline.

---

## 2. Simple Explanation

A system becomes low latency when it can complete one unit of work quickly and predictably.

In EdgeFlux-Lite, one unit of work may be:

```text
Receive machine event
        ↓
Decode event
        ↓
Process event
        ↓
Publish event
```

Low latency means this path should take as little time as possible.

But there is one more important word:

```text
Predictable
```

A system is not truly low latency if it is fast most of the time but suddenly becomes slow randomly.

---

## 3. Real-World Analogy

Imagine two restaurants.

### Restaurant A

Most of the time, it serves food in 5 minutes.

But sometimes, it suddenly takes 45 minutes.

### Restaurant B

It always serves food in 7 minutes.

For a real-time system, Restaurant B is often better.

Why?

Because predictable response is easier to trust.

In low-latency systems, consistency matters.

---

## 4. Fast Is Not Enough

Many beginners think low latency means:

```text
Make the code fast.
```

That is only partially correct.

A better understanding is:

```text
Make the system fast, predictable, measurable, and stable under load.
```

This means we care about:

- how data enters the system
- how memory is used
- how many times data is copied
- whether threads block each other
- whether queues become full
- whether the network is slow
- whether garbage collection exists
- whether the operating system delays execution
- whether logs or database writes slow the main path

---

## 5. Main Causes of Latency

Latency can come from many places.

### 5.1 Network Delay

When data travels over a network, it takes time.

Examples:

```text
PLC to gateway
Gateway to cloud
Client to server
Server to database
```

Network latency depends on:

- physical distance
- network congestion
- packet loss
- protocol overhead
- Wi-Fi vs wired Ethernet

---

### 5.2 CPU Work

Every operation needs CPU time.

Examples:

- parsing data
- converting data types
- applying rules
- calculating values
- serializing messages

If CPU work is heavy, latency increases.

---

### 5.3 Memory Allocation

When a program repeatedly asks the operating system for new memory, it can become slower.

Example:

```rust
let message = String::from("temperature=45");
```

This may allocate memory.

In ultra-low-latency systems, unnecessary allocation is avoided.

We will learn this slowly in later steps.

---

### 5.4 Data Copying

Copying data from one place to another takes time.

Small copies may not matter.

But repeated copies in a high-frequency system can increase latency.

Example:

```text
Network buffer
    ↓ copy
Parser buffer
    ↓ copy
Application object
    ↓ copy
Queue message
    ↓ copy
Publisher buffer
```

Zero-copy design tries to reduce this.

We will learn zero-copy later.

---

### 5.5 Locks

A lock protects shared data.

But if one thread holds the lock, another thread may wait.

Waiting increases latency.

Example:

```text
Thread A holds lock
Thread B waits
Event processing delayed
```

This is why low-latency systems often use careful concurrency design.

Later we will learn:

```text
mutex
atomic operations
lock-free queues
single-writer design
```

---

### 5.6 Blocking Operations

A blocking operation makes the current task wait.

Examples:

- waiting for file read
- waiting for database response
- waiting for network response
- sleeping
- slow logging

Blocking is dangerous in low-latency paths.

In EdgeFlux-Lite, we will avoid blocking operations in the hot path.

---

### 5.7 Logging Too Much

Logging is useful.

But excessive logging inside the critical path can slow the system.

Example:

```text
Receive event
Log event
Decode event
Log decoded event
Process event
Log processed event
Publish event
Log published event
```

This may look helpful but can damage latency.

In production low-latency systems, logging must be controlled carefully.

---

## 6. Hot Path

A very important term:

```text
Hot path
```

The hot path is the most important, frequently executed path in the system.

In EdgeFlux-Lite, the hot path is:

```text
Receive event
        ↓
Decode event
        ↓
Send to internal pipeline
        ↓
Process event
        ↓
Publish event
```

Anything inside the hot path must be optimized carefully.

Anything not required immediately should be moved outside the hot path.

---

## 7. Cold Path

The cold path is code that does not run frequently or does not directly affect real-time processing.

Examples:

- loading configuration
- printing startup information
- initializing connections
- creating folders
- reading environment variables
- showing help messages

Cold path code can be less optimized.

Low-latency engineers focus heavily on the hot path.

---

## 8. Rust Code: Fast Work vs Slow Work

This code compares a fast operation with a deliberately slow operation.

Create or replace:

```text
src/main.rs
```

with this code:

```rust
// Bring Instant into the program so we can measure elapsed time.
use std::time::Instant;

// Bring sleep into the program so we can simulate blocking delay.
use std::thread::sleep;

// Bring Duration into the program so we can describe a 10 millisecond pause.
use std::time::Duration;

// Start the main function where the program begins.
fn main() {
    // Measure a fast operation.
    measure_fast_work();

    // Measure a deliberately slow operation.
    measure_slow_work();
}

// Define a function that measures a very small CPU operation.
fn measure_fast_work() {
    // Capture the time before fast work starts.
    let start_time = Instant::now();

    // Perform a simple calculation to represent fast CPU work.
    let result = 100 + 200;

    // Calculate how long the fast work took.
    let elapsed_time = start_time.elapsed();

    // Print the result so the compiler keeps the calculation meaningful.
    println!("Fast work result: {}", result);

    // Print the latency of the fast operation.
    println!("Fast work latency: {:?}", elapsed_time);
}

// Define a function that measures deliberately slow work.
fn measure_slow_work() {
    // Capture the time before slow work starts.
    let start_time = Instant::now();

    // Pause the program for 10 milliseconds to simulate blocking delay.
    sleep(Duration::from_millis(10));

    // Store a result after the delay.
    let result = 300;

    // Calculate how long the slow work took.
    let elapsed_time = start_time.elapsed();

    // Print the result of the slow work.
    println!("Slow work result: {}", result);

    // Print the latency of the slow operation.
    println!("Slow work latency: {:?}", elapsed_time);
}
```

---

## 9. Expected Output

Your output may look like this:

```text
Fast work result: 300
Fast work latency: 125ns
Slow work result: 300
Slow work latency: 10.2ms
```

Your exact numbers may be different.

That is normal.

---

## 10. What This Code Teaches

The fast operation may finish in nanoseconds or microseconds.

The slow operation takes around 10 milliseconds because we forced the program to sleep.

This shows an important point:

```text
A single blocking operation can dominate total latency.
```

Even if the rest of your code is fast, one blocking call can make the whole event path slow.

---

## 11. Why Sleep Is Used Here

In real systems, slow work may come from:

- database call
- network wait
- disk write
- slow API call
- waiting for a lock
- overloaded thread
- synchronous logging

We used `sleep` only to simulate delay in a simple way.

This helps you see the difference clearly.

---

## 12. EdgeFlux-Lite Design Lesson

In EdgeFlux-Lite, we should not put slow work directly in the hot path.

Bad design:

```text
Receive event
        ↓
Decode event
        ↓
Write to database immediately
        ↓
Publish event
```

Better design:

```text
Receive event
        ↓
Decode event
        ↓
Send to fast internal queue
        ↓
Publish event quickly

Database writing happens separately
```

The goal is to keep the main event path fast.

---

## 13. Low-Latency Design Principles

For now, remember these principles:

```text
Measure first.
Keep the hot path small.
Avoid blocking operations in the hot path.
Avoid unnecessary memory allocation.
Avoid unnecessary data copying.
Avoid unnecessary locks.
Separate critical work from non-critical work.
Track p50, p95, and p99 latency.
```

You do not need to master all of these today.

We will learn them one by one.

---

## 14. Common Beginner Mistake

Beginner mistake:

```text
I used Rust, so my system is low latency.
```

Correct thinking:

```text
Rust gives control and performance, but design decides latency.
```

Rust helps because it gives:

- memory safety without garbage collection
- predictable ownership
- strong type system
- good concurrency support
- high performance

But bad architecture can still make a Rust system slow.

---

## 15. Why Rust Is Useful for Low Latency

Rust is a strong choice because:

```text
It does not use a garbage collector.
It gives control over memory.
It can produce very fast native binaries.
It supports safe concurrency.
It works well for network services.
It has async support through Tokio.
```

But Rust alone is not magic.

We must design carefully.

---

## 16. LinkedIn Learning Note

You can later use this idea in a post:

```text
Low latency is not a single optimization.

It is a design discipline:
- keep the hot path small
- avoid blocking work
- reduce unnecessary copying
- measure every stage
- track p99 latency, not just average

This is the mindset I am applying while building EdgeFlux-Lite in Rust.
```

---

## 17. Mini Practice Task

Run the code 5 times.

Record both values:

```text
Run 1:
Fast work latency:
Slow work latency:

Run 2:
Fast work latency:
Slow work latency:

Run 3:
Fast work latency:
Slow work latency:

Run 4:
Fast work latency:
Slow work latency:

Run 5:
Fast work latency:
Slow work latency:
```

Observe:

- Does fast latency change?
- Does slow latency stay near 10 milliseconds?
- Is slow latency exactly 10 milliseconds or slightly more?
- Why do you think it is slightly more?

---

## 18. Key Takeaways

- Low latency means fast and predictable event processing.
- Fast average performance is not enough.
- Blocking operations can damage latency.
- The hot path is the most important path in the system.
- Keep slow work away from the hot path.
- Rust helps, but system design matters more.
- EdgeFlux-Lite must be designed around measurement, not assumptions.

---

## 19. What Comes Next

In Step 3, we will learn:

```text
Difference between latency and throughput
```

This is important because many beginners confuse these two terms.

A system can have high throughput but still bad latency.
