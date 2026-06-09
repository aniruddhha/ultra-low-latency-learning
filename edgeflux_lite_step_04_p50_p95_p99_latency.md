# Step 4: Understanding p50, p95, and p99 Latency

## 1. Learning Goal

By the end of this step, you should understand what **p50**, **p95**, and **p99 latency** mean.

This is one of the most important concepts in ultra-low-latency system design.

For **EdgeFlux-Lite**, this is critical because we do not want to measure only average latency.

We want to understand how the system behaves for most events and for the slowest important events.

---

## 2. Simple Explanation

When a system processes many events, every event may take a slightly different amount of time.

Example:

```text
Event 1 latency: 1 ms
Event 2 latency: 2 ms
Event 3 latency: 1 ms
Event 4 latency: 5 ms
Event 5 latency: 50 ms
```

If we only calculate average latency, we may miss the fact that one event was very slow.

This is why low-latency systems use percentiles.

---

## 3. What Is a Percentile?

A percentile tells us:

> What latency value covers a certain percentage of events?

For example:

```text
p50 latency = 50% of events completed at or below this latency.
p95 latency = 95% of events completed at or below this latency.
p99 latency = 99% of events completed at or below this latency.
```

---

## 4. Real-World Analogy

Imagine 100 people standing in a queue at a ticket counter.

Each person takes a different amount of time to finish.

If we sort all 100 people by waiting time:

```text
Fastest person
Second fastest person
Third fastest person
...
Slowest person
```

Then:

```text
p50 = waiting time of the 50th person
p95 = waiting time of the 95th person
p99 = waiting time of the 99th person
```

So p99 tells us about the slower end of the system.

It does not mean the absolute worst event.

It means the value below which 99% of events completed.

---

## 5. Why Average Latency Is Not Enough

Suppose we have these latency values:

```text
1 ms, 1 ms, 1 ms, 1 ms, 100 ms
```

Average latency is:

```text
(1 + 1 + 1 + 1 + 100) / 5 = 20.8 ms
```

But this average hides the problem.

Four events were very fast.

One event was very slow.

In real-time systems, that one slow event may matter a lot.

Example:

```text
Machine emergency signal delayed
Fraud detection delayed
Trading signal delayed
Game state update delayed
```

This is why p95 and p99 are more useful than average for low-latency design.

---

## 6. Meaning of p50

p50 means median latency.

Simple meaning:

```text
50% of events completed at or below this latency.
```

If p50 is 1 ms, then half of the events completed in 1 ms or less.

p50 shows the normal experience.

But p50 does not show the slow events.

---

## 7. Meaning of p95

p95 means:

```text
95% of events completed at or below this latency.
```

If p95 is 5 ms, then 95% of events completed in 5 ms or less.

Only 5% of events were slower than this.

p95 gives a better view of real-world performance than average.

---

## 8. Meaning of p99

p99 means:

```text
99% of events completed at or below this latency.
```

If p99 is 10 ms, then 99% of events completed in 10 ms or less.

Only 1% of events were slower than this.

For ultra-low-latency systems, p99 is very important.

Why?

Because users, machines, or downstream systems often feel the slow events, not the average.

---

## 9. Tail Latency

The slowest part of latency distribution is called the tail.

Example sorted latencies:

```text
1, 1, 1, 2, 2, 3, 4, 5, 10, 100
```

The values near the end are the tail:

```text
10, 100
```

Tail latency means latency experienced by the slower events.

p95 and p99 help us understand tail latency.

Ultra-low-latency engineers care deeply about tail latency.

---

## 10. Simple Example

Suppose we processed 10 events.

Sorted latency values:

```text
1 ms
1 ms
2 ms
2 ms
3 ms
3 ms
4 ms
5 ms
8 ms
20 ms
```

Approximate interpretation:

```text
p50 is around 3 ms
p95 is around 20 ms
p99 is around 20 ms
```

Because with only 10 values, high percentiles often point near the maximum value.

In real systems, we usually measure thousands or millions of events.

---

## 11. Rust Code: Calculate p50, p95, and p99

This code uses a list of sample latency values.

Later, we will collect these values from real event processing.

Create or replace:

```text
src/main.rs
```

with this code:

```rust
// Start the main function where the program begins.
fn main() {
    // Create sample latency values in microseconds.
    let mut latencies_micros = vec![
        100, 110, 120, 130, 140,
        150, 160, 170, 180, 190,
        200, 210, 220, 230, 240,
        250, 260, 270, 280, 1000,
    ];

    // Sort latency values from smallest to largest.
    latencies_micros.sort();

    // Calculate p50 latency.
    let p50 = percentile(&latencies_micros, 50.0);

    // Calculate p95 latency.
    let p95 = percentile(&latencies_micros, 95.0);

    // Calculate p99 latency.
    let p99 = percentile(&latencies_micros, 99.0);

    // Print all sorted latency values.
    println!("Sorted latencies: {:?}", latencies_micros);

    // Print p50 latency.
    println!("p50 latency: {} µs", p50);

    // Print p95 latency.
    println!("p95 latency: {} µs", p95);

    // Print p99 latency.
    println!("p99 latency: {} µs", p99);
}

// Define a function that calculates the requested percentile.
fn percentile(sorted_values: &[u64], percentile_value: f64) -> u64 {
    // Calculate the position inside the sorted list.
    let index = ((percentile_value / 100.0) * (sorted_values.len() as f64 - 1.0)).round() as usize;

    // Return the value at the calculated index.
    sorted_values[index]
}
```

---

## 12. Line-by-Line Explanation

```rust
fn main() {
```

This is where the Rust program starts.

---

```rust
let mut latencies_micros = vec![ ... ];
```

This creates a vector of latency values.

Each number represents one event latency in microseconds.

We use `mut` because we need to sort the vector.

---

```rust
latencies_micros.sort();
```

This sorts the latency values from smallest to largest.

Percentile calculation needs sorted values.

---

```rust
let p50 = percentile(&latencies_micros, 50.0);
```

This calculates p50 latency.

We pass a reference to the sorted latency list.

---

```rust
let p95 = percentile(&latencies_micros, 95.0);
```

This calculates p95 latency.

---

```rust
let p99 = percentile(&latencies_micros, 99.0);
```

This calculates p99 latency.

---

```rust
println!("Sorted latencies: {:?}", latencies_micros);
```

This prints the sorted latency list.

`{:?}` is used because we are printing a vector.

---

```rust
fn percentile(sorted_values: &[u64], percentile_value: f64) -> u64 {
```

This defines a reusable function to calculate a percentile.

`sorted_values: &[u64]` means the function receives a borrowed slice of unsigned integer values.

The function does not take ownership of the vector.

---

```rust
let index = ((percentile_value / 100.0) * (sorted_values.len() as f64 - 1.0)).round() as usize;
```

This calculates the index position for the percentile.

For example:

```text
p50 means around the middle index.
p95 means near the end.
p99 means very near the end.
```

---

```rust
sorted_values[index]
```

This returns the latency value at the calculated percentile position.

---

## 13. Expected Output

Your output may look like this:

```text
Sorted latencies: [100, 110, 120, 130, 140, 150, 160, 170, 180, 190, 200, 210, 220, 230, 240, 250, 260, 270, 280, 1000]
p50 latency: 200 µs
p95 latency: 280 µs
p99 latency: 1000 µs
```

Your output should be similar.

---

## 14. What This Output Means

The p50 value shows the middle behavior.

The p95 value shows the slower end.

The p99 value shows the very slow end.

Notice that one large value:

```text
1000 µs
```

has a big effect on p99.

This is exactly why p99 matters.

Average may not clearly show this slow event.

---

## 15. Why p99 Is Important for Your Branding

If you want to establish yourself as an **Ultra-Low-Latency System Designer**, you must speak in terms of p99.

Beginner statement:

```text
My system is fast.
```

Better statement:

```text
My system processed 100,000 events/second.
```

Stronger low-latency statement:

```text
My system maintained p99 latency under 2 ms during a 100,000 events/second load test.
```

This sounds much more serious.

---

## 16. EdgeFlux-Lite Design Lesson

In EdgeFlux-Lite, every event will record timestamps.

Example:

```text
received_at
decoded_at
queued_at
processed_at
published_at
```

Then we can calculate:

```text
ingestion latency
decode latency
queue wait latency
processing latency
publish latency
end-to-end latency
```

For each stage, we can calculate:

```text
p50
p95
p99
max
```

This will make EdgeFlux-Lite look like a real engineering project.

---

## 17. Simple Stage-Wise Example

Later, we want output like this:

```text
Stage                 p50       p95       p99
------------------------------------------------
Decode                80 µs     140 µs    220 µs
Queue Wait            30 µs     90 µs     300 µs
Processing            120 µs    240 µs    450 µs
Publishing            300 µs    800 µs    1.6 ms
End-to-End            600 µs    1.4 ms    2.3 ms
```

This kind of reporting proves that you understand latency engineering.

---

## 18. Common Beginner Mistakes

### Mistake 1

```text
Only showing average latency.
```

Average is not enough.

---

### Mistake 2

```text
Ignoring rare slow events.
```

Rare slow events are exactly what p99 exposes.

---

### Mistake 3

```text
Confusing p99 with maximum latency.
```

p99 is not the maximum.

p99 means 99% of events were completed at or below this value.

Maximum latency is the single slowest event.

---

### Mistake 4

```text
Using very small sample size.
```

Percentiles are more meaningful with larger data sets.

Use thousands or millions of events for serious benchmarking.

---

## 19. Mini Practice Task

Change the latency vector and test again.

Try this list:

```rust
let mut latencies_micros = vec![
    100, 100, 100, 100, 100,
    100, 100, 100, 100, 5000,
];
```

Observe:

```text
What happens to p50?
What happens to p95?
What happens to p99?
Why does one slow value matter?
```

Then try this:

```rust
let mut latencies_micros = vec![
    100, 110, 120, 130, 140,
    150, 160, 170, 180, 190,
    200, 210, 220, 230, 240,
    250, 260, 270, 280, 290,
];
```

Observe:

```text
How does p99 change when there is no extreme slow value?
```

---

## 20. LinkedIn Learning Note

Later, you can convert this into a LinkedIn post:

```text
Average latency is not enough in real-time systems.

A system may look fast on average but still have dangerous slow events.

That is why I am measuring:
- p50 for normal behavior
- p95 for slower-end behavior
- p99 for tail latency

In EdgeFlux-Lite, the goal is not just high throughput.
The goal is predictable p99 latency.
```

---

## 21. Key Takeaways

- p50 means 50% of events completed at or below this latency.
- p95 means 95% of events completed at or below this latency.
- p99 means 99% of events completed at or below this latency.
- Average latency can hide slow events.
- p99 helps expose tail latency.
- Tail latency matters in real-time systems.
- Serious low-latency projects report p50, p95, p99, max latency, and throughput.
- EdgeFlux-Lite should be designed around stage-wise latency measurement.

---

## 22. What Comes Next

In Step 5, we will learn:

```text
Basic Rust TCP server and client
```

This will be our first step toward real event ingestion.

We will keep it simple and understand every line.
