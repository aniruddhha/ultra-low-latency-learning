# Step 1: What Is Latency?

## 1. Learning Goal

By the end of this step, you should clearly understand what latency means in a system and why ultra-low-latency systems focus on reducing the time taken by one event to travel from start to finish.

This is the first foundation for building **EdgeFlux-Lite**, your Rust-based ultra-low-latency event pipeline.

---

## 2. Simple Explanation

**Latency** means the time delay between starting an action and getting the result.

In software systems, latency usually means:

> How much time does one request, message, or event take to move from source to destination?

For example:

- A sensor sends machine temperature data.
- The gateway receives it.
- The gateway processes it.
- The gateway publishes it to another system.

The time taken from receiving the event to publishing it is latency.

---

## 3. Real-World Analogy

Imagine you press a doorbell.

The latency is the time between:

```text
You press the bell
        ↓
Someone hears it and opens the door
```

If the person opens the door in 1 second, latency is 1 second.

If the person opens the door after 10 seconds, latency is 10 seconds.

In ultra-low-latency systems, we want this delay to be as small and predictable as possible.

---

## 4. Why Latency Matters

In normal applications, a delay of 100 milliseconds or 500 milliseconds may be acceptable.

But in real-time systems, delay can create serious problems.

Examples:

### Industrial IoT

A machine temperature crosses a danger limit.

If the alert is delayed, the machine may continue running in unsafe condition.

### Trading Systems

A price update arrives late.

The system may make a decision based on old data.

### Gaming

A player moves, but the server reacts late.

The game feels laggy.

### Fraud Detection

A suspicious payment happens.

If detection is late, the payment may already be completed.

---

## 5. Low Latency vs Ultra-Low Latency

These terms are relative, but we can understand them simply.

```text
Normal latency:
Response is acceptable for users.

Low latency:
Response is fast enough for real-time experience.

Ultra-low latency:
Response is extremely fast, often measured in microseconds or very few milliseconds.
```

For EdgeFlux-Lite, our goal is not just to say “fast”.

Our goal is to **measure** latency and improve it step by step.

---

## 6. Important Time Units

You will often see these time units in low-latency systems.

| Unit | Meaning | Example |
|---|---|---|
| Second | 1 full second | Page loading slowly |
| Millisecond | 1/1000 of a second | API response time |
| Microsecond | 1/1,000,000 of a second | Internal event handoff |
| Nanosecond | 1/1,000,000,000 of a second | CPU-level operations |

Simple conversion:

```text
1 second = 1000 milliseconds
1 millisecond = 1000 microseconds
1 microsecond = 1000 nanoseconds
```

Ultra-low-latency systems often care about microseconds and sometimes nanoseconds.

But we will start with milliseconds and microseconds slowly.

---

## 7. First Rust Program: Measure Simple Latency

In this first code, we will measure how much time a small operation takes.

We will not build a server yet.

We will only measure the time taken by one simple action.

---

## 8. Rust Code

Create a new file:

```text
src/main.rs
```

Add this code:

```rust
// Bring Instant into the program so we can measure time.
use std::time::Instant;

// Start the main function where the program begins.
fn main() {
    // Capture the current time before the work starts.
    let start_time = Instant::now();

    // Perform a small operation that represents some work.
    let result = 10 + 20;

    // Capture the total time elapsed since start_time.
    let elapsed_time = start_time.elapsed();

    // Print the result of the work.
    println!("Result: {}", result);

    // Print how much time the operation took.
    println!("Latency: {:?}", elapsed_time);
}
```

---

## 9. Line-by-Line Explanation

```rust
use std::time::Instant;
```

This imports `Instant`.

`Instant` is used to measure time accurately inside a running program.

---

```rust
fn main() {
```

This is the starting point of the Rust program.

When you run the program, execution starts here.

---

```rust
let start_time = Instant::now();
```

This records the current time before the operation starts.

Think of it like starting a stopwatch.

---

```rust
let result = 10 + 20;
```

This is the small operation we are measuring.

In real systems, this could be:

- reading a message
- decoding data
- sending an event
- writing to a queue
- publishing to network

For now, it is just simple addition.

---

```rust
let elapsed_time = start_time.elapsed();
```

This calculates how much time passed after `start_time`.

Think of it like stopping the stopwatch and checking the duration.

---

```rust
println!("Result: {}", result);
```

This prints the result of the operation.

---

```rust
println!("Latency: {:?}", elapsed_time);
```

This prints the measured latency.

The `{:?}` format is used because `elapsed_time` is a duration type.

---

## 10. Expected Output

Your output may look like this:

```text
Result: 30
Latency: 125ns
```

Or:

```text
Result: 30
Latency: 1.2µs
```

Or something different.

That is okay.

Latency can change from run to run.

---

## 11. Why Output Changes Every Time

You may run the same program multiple times and see different latency values.

That happens because your computer is doing many things at the same time:

- operating system scheduling
- background processes
- CPU frequency changes
- memory access variation
- terminal output overhead

This is very important.

In ultra-low-latency systems, we do not only care about the best result.

We care about consistency.

---

## 12. First Important Lesson

Do not trust only one latency number.

One run does not prove anything.

For serious low-latency work, we need to measure many events and understand latency distribution.

Later we will learn:

```text
p50 latency
p95 latency
p99 latency
maximum latency
jitter
```

But for Step 1, just remember:

> Latency is the time taken by one event or operation to complete.

---

## 13. How This Connects to EdgeFlux-Lite

In EdgeFlux-Lite, every machine event will pass through multiple stages.

Example:

```text
Machine Data Received
        ↓
Decode Message
        ↓
Create Internal Event
        ↓
Send Through Pipeline
        ↓
Process Event
        ↓
Publish Output
```

Each stage adds some latency.

Our job as a low-latency system designer is to:

```text
Measure each stage
Reduce unnecessary delay
Avoid unnecessary memory copies
Avoid blocking operations
Keep latency predictable
Track p50, p95, and p99 latency
```

---

## 14. LinkedIn Learning Note

After this step, you should not post big claims yet.

But you can prepare this thought:

```text
Low latency is not just about making code fast.

It starts with measuring how long one event takes to move through the system.

In EdgeFlux-Lite, I am starting with the foundation: measuring latency before optimizing anything.
```

This shows the right engineering mindset.

---

## 15. Mini Practice Task

Run the program 5 times.

Write down the latency values.

Example:

```text
Run 1: ______
Run 2: ______
Run 3: ______
Run 4: ______
Run 5: ______
```

Observe:

- Are all values same?
- Are some values higher?
- Does the first run behave differently?
- What happens if other apps are open?

---

## 16. Key Takeaways

- Latency means delay.
- In systems, latency means the time taken by one operation, request, message, or event.
- Ultra-low-latency systems try to reduce and control this delay.
- One latency measurement is not enough.
- Latency changes because the computer is shared by many processes.
- Before optimizing, we must measure.
- EdgeFlux-Lite will be built around measured latency, not guesswork.

---

## 17. What Comes Next

In Step 2, we will learn:

```text
What makes a system low latency?
```

We will understand why systems become slow and what causes delay inside software.
