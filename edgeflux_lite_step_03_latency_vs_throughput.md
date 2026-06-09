# Step 3: Latency vs Throughput

## 1. Learning Goal

By the end of this step, you should clearly understand the difference between **latency** and **throughput**.

This is very important because many beginners confuse these two terms.

For **EdgeFlux-Lite**, we need to care about both, but our main branding goal is **predictable low latency**, especially p99 latency.

---

## 2. Simple Explanation

### Latency

Latency means:

> How much time does one event take to complete?

Example:

```text
One machine event enters EdgeFlux-Lite
        ↓
It gets decoded
        ↓
It gets processed
        ↓
It gets published
```

If this one event takes 2 milliseconds, then the latency for that event is 2 milliseconds.

### Throughput

Throughput means:

> How many events can the system process in a given time?

Example:

```text
EdgeFlux-Lite processes 100,000 events per second
```

That means the throughput is:

```text
100,000 events/second
```

---

## 3. Real-World Analogy

Imagine a highway toll booth.

Latency is the time taken by **one car** to pass through the toll booth.

Throughput is the total number of cars that pass through the toll booth in one hour.

So:

```text
Latency = time taken by one car
Throughput = number of cars handled per time period
```

---

## 4. Why This Difference Matters

A system can have high throughput but still bad latency.

Example:

```text
System processes 1,000,000 events per second
```

This sounds good.

But if some events wait for 5 seconds before processing, then it is not good for real-time systems.

For ultra-low-latency design, we care about:

```text
How fast each important event moves through the system.
```

Not only total volume.

---

## 5. Batch Processing Example

Batching can increase throughput but may increase latency.

Example:

```text
Wait until 1000 events are collected
        ↓
Process all 1000 together
```

This may be efficient for throughput.

But the first event in the batch waits longer.

So:

```text
Batching can improve throughput.
Batching can hurt latency.
```

This is a key design trade-off.

---

## 6. Low-Latency Mindset

A low-latency system designer asks:

```text
How long did this one event take?
Why did it wait?
Where did it wait?
Can I reduce the waiting?
Is the delay predictable?
What is the p99 latency?
```

A throughput-focused system designer asks:

```text
How many events did we process per second?
Can we process more?
Can batching help?
Can parallel workers help?
```

Both are important.

But your LinkedIn positioning is:

```text
Ultra-Low-Latency System Designer
```

So we will always measure event-level delay.

---

## 7. Rust Code: Measuring Latency and Throughput

In this code, we will process multiple events.

We will measure:

```text
Latency of each event
Total throughput of all events
```

Create or replace:

```text
src/main.rs
```

with this code:

```rust
// Bring Instant into the program so we can measure elapsed time.
use std::time::Instant;

// Define how many events we want to process in this example.
const EVENT_COUNT: usize = 10_000;

// Start the main function where the program begins.
fn main() {
    // Capture the time before the full workload starts.
    let total_start_time = Instant::now();

    // Create a variable to store total latency across all events.
    let mut total_latency_nanos: u128 = 0;

    // Process many events one by one.
    for event_id in 0..EVENT_COUNT {
        // Capture the time before processing this single event.
        let event_start_time = Instant::now();

        // Process one event using a small function.
        let processed_value = process_event(event_id);

        // Measure how much time this single event took.
        let event_latency = event_start_time.elapsed();

        // Add this event latency to the total latency counter.
        total_latency_nanos += event_latency.as_nanos();

        // Use the processed value so the compiler does not ignore the work.
        if processed_value == usize::MAX {
            // This line will almost never run, but it keeps the example safe.
            println!("Unexpected value");
        }
    }

    // Measure the total time taken to process all events.
    let total_elapsed_time = total_start_time.elapsed();

    // Calculate average latency per event in nanoseconds.
    let average_latency_nanos = total_latency_nanos / EVENT_COUNT as u128;

    // Calculate throughput as events processed per second.
    let throughput = EVENT_COUNT as f64 / total_elapsed_time.as_secs_f64();

    // Print the number of processed events.
    println!("Events processed: {}", EVENT_COUNT);

    // Print the total time taken for all events.
    println!("Total time: {:?}", total_elapsed_time);

    // Print the average latency per event.
    println!("Average latency per event: {} ns", average_latency_nanos);

    // Print the throughput.
    println!("Throughput: {:.2} events/second", throughput);
}

// Define a function that simulates processing one event.
fn process_event(event_id: usize) -> usize {
    // Multiply the event id by 2 to simulate a tiny processing step.
    event_id * 2
}
```

---

## 8. Line-by-Line Explanation

```rust
use std::time::Instant;
```

This imports `Instant`, which helps us measure time.

```rust
const EVENT_COUNT: usize = 10_000;
```

This defines the number of events we will process.

```rust
let total_start_time = Instant::now();
```

This starts the stopwatch for the complete workload. This helps us calculate throughput.

```rust
let mut total_latency_nanos: u128 = 0;
```

This variable stores the total latency of all individual events.

```rust
for event_id in 0..EVENT_COUNT {
```

This loop processes events from 0 to 9999.

```rust
let event_start_time = Instant::now();
```

This starts the stopwatch for one event. This helps us measure latency.

```rust
let processed_value = process_event(event_id);
```

This processes one event. Later, this could become decoding, rule processing, or publishing telemetry.

```rust
let event_latency = event_start_time.elapsed();
```

This measures how long one event took. That is latency.

```rust
total_latency_nanos += event_latency.as_nanos();
```

This adds the latency of this event to the total latency counter.

```rust
let total_elapsed_time = total_start_time.elapsed();
```

This measures how long the entire workload took. That is needed to calculate throughput.

```rust
let average_latency_nanos = total_latency_nanos / EVENT_COUNT as u128;
```

This calculates average latency per event.

```rust
let throughput = EVENT_COUNT as f64 / total_elapsed_time.as_secs_f64();
```

This calculates how many events were processed per second. That is throughput.

---

## 9. Expected Output

Your output may look like this:

```text
Events processed: 10000
Total time: 420µs
Average latency per event: 22 ns
Throughput: 23809523.81 events/second
```

Your exact numbers will be different.

That is normal.

---

## 10. What This Code Teaches

This code shows two different measurements.

Latency:

```text
Average latency per event: 22 ns
```

Throughput:

```text
Throughput: 23809523.81 events/second
```

Latency tells us how long one event took.

Throughput tells us how many events were processed per second.

---

## 11. Important Warning

This benchmark is not production-grade.

Why?

Because the work is too simple.

The compiler and CPU may optimize heavily.

Also, measuring extremely tiny operations is difficult.

But for learning, this example is useful because it shows the difference between:

```text
event-level latency
```

and

```text
total system throughput
```

Later, we will build a better benchmark harness.

---

## 12. Average Latency Problem

Average latency can hide bad events.

Example:

```text
Event 1: 1 ms
Event 2: 1 ms
Event 3: 1 ms
Event 4: 1 ms
Event 5: 100 ms
```

Average latency:

```text
(1 + 1 + 1 + 1 + 100) / 5 = 20.8 ms
```

The average says 20.8 ms.

But one event was 100 ms.

In real-time systems, that one slow event may be a serious problem.

This is why we later study:

```text
p50
p95
p99
maximum latency
jitter
```

---

## 13. EdgeFlux-Lite Design Lesson

For EdgeFlux-Lite, we will measure both:

```text
Latency:
How long one event takes through the pipeline.

Throughput:
How many events per second the pipeline can handle.
```

But for your positioning, the more important question is:

```text
Can the system keep p99 latency predictable under load?
```

That is what makes the project look serious.

---

## 14. Example EdgeFlux-Lite Metrics

Later, we want metrics like:

```text
Events received: 1,000,000
Throughput: 80,000 events/second
p50 latency: 400 µs
p95 latency: 900 µs
p99 latency: 1.7 ms
max latency: 4.3 ms
dropped events: 0
```

This looks like a real low-latency engineering project.

---

## 15. Common Beginner Mistakes

### Mistake 1

```text
High throughput means low latency.
```

Not always true.

### Mistake 2

```text
Average latency is enough.
```

Not enough.

### Mistake 3

```text
Only code speed matters.
```

Not enough.

Architecture, queues, memory, operating system, network, logging, and backpressure all matter.

---

## 16. LinkedIn Learning Note

Later, you can convert this into a LinkedIn post:

```text
Latency and throughput are not the same.

Throughput tells us how many events a system can process per second.

Latency tells us how long one event takes to complete.

In ultra-low-latency systems, high throughput is not enough.

The real question is:
Can the system keep p99 latency predictable under load?

This is one of the core ideas I am applying while building EdgeFlux-Lite in Rust.
```

---

## 17. Mini Practice Task

Run the Rust program 5 times.

Record:

```text
Run 1:
Total time:
Average latency:
Throughput:

Run 2:
Total time:
Average latency:
Throughput:

Run 3:
Total time:
Average latency:
Throughput:

Run 4:
Total time:
Average latency:
Throughput:

Run 5:
Total time:
Average latency:
Throughput:
```

Observe:

- Does throughput change every run?
- Does average latency change every run?
- Why are values not exactly the same?
- What happens if you increase `EVENT_COUNT` to `1_000_000`?

---

## 18. Key Takeaways

- Latency means time taken by one event.
- Throughput means number of events processed per time period.
- A system can have high throughput but still bad latency.
- Batch processing can improve throughput but increase latency.
- Average latency is useful but not enough.
- Serious low-latency systems measure p50, p95, and p99.
- EdgeFlux-Lite must track both latency and throughput.
- Your LinkedIn positioning should focus on predictable p99 latency, not just speed.

---

## 19. What Comes Next

In Step 4, we will learn:

```text
What are p50, p95, and p99 latency?
```

This is one of the most important topics for becoming an ultra-low-latency system designer.
