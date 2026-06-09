# Step 15: Build an Internal Event Pipeline

## 1. Learning Goal

By the end of this step, you should understand how to build a simple internal event pipeline using:

```text
producer
bounded channel
consumer
queue wait measurement
processing latency measurement
summary metrics
```

This is a major step toward **EdgeFlux-Lite**.

Until now, we learned concepts separately:

```text
latency
throughput
p50/p95/p99
TCP basics
event generator
queues
Tokio
zero-copy basics
binary protocol basics
locks and atomics
```

Now we start combining them into one pipeline.

---

## 2. What Is an Internal Event Pipeline?

An internal event pipeline is the path an event follows inside the application.

Example:

```text
Event generated
        ↓
Event sent to channel
        ↓
Event received by processor
        ↓
Event processed
        ↓
Metrics updated
```

In a real gateway, this becomes:

```text
Network ingestion
        ↓
Decode event
        ↓
Internal queue/channel
        ↓
Processor
        ↓
Publisher
        ↓
Metrics
```

---

## 3. Simple Explanation

We will create two async tasks:

```text
Producer task
Consumer task
```

The producer creates events and sends them into a channel.

The consumer receives events from the channel and processes them.

Between producer and consumer, the channel acts like a queue.

```text
Producer
   ↓
Bounded channel
   ↓
Consumer
```

---

## 4. Why Use a Bounded Channel?

A bounded channel has a fixed capacity.

Example:

```text
channel capacity = 1000 events
```

If the channel is full, the producer cannot keep pushing freely.

This is important because unlimited queues can hide overload.

### Unbounded queue problem

```text
Producer sends too fast
Consumer is slow
Queue grows forever
Memory usage increases
Latency increases
System may crash
```

### Bounded channel benefit

```text
Queue has limit
Overload becomes visible
Backpressure can happen
Memory usage is controlled
```

In production systems, bounded queues are safer.

---

## 5. What Is Backpressure?

Backpressure means the system pushes back when it cannot keep up.

Example:

```text
Producer wants to send event
        ↓
Channel is full
        ↓
Producer must wait
```

This waiting tells us:

```text
Consumer is slower than producer
```

Backpressure prevents unlimited memory growth.

But it may increase producer-side latency.

This is an important trade-off.

---

## 6. What We Will Build

We will build:

```text
1. Event struct with timestamps
2. Producer task
3. Bounded Tokio channel
4. Consumer task
5. Queue wait measurement
6. Processing latency measurement
7. p50/p95/p99 summary
```

This is not the final EdgeFlux-Lite architecture yet.

But it is the first realistic internal pipeline.

---

## 7. Project Setup

Create a new Rust project:

```bash
cargo new edgeflux_internal_pipeline
cd edgeflux_internal_pipeline
```

Open `Cargo.toml` and add Tokio:

```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

Replace `src/main.rs` with the code below.

---

## 8. Rust Code: Internal Event Pipeline

```rust
use std::time::Instant;
use tokio::sync::mpsc;

const EVENT_COUNT: u64 = 10_000;
const CHANNEL_CAPACITY: usize = 1_000;

#[derive(Debug)]
struct Event {
    id: u64,
    machine_id: u32,
    temperature: f64,
    created_at: Instant,
    queued_at: Instant,
}

struct Metrics {
    queue_wait_nanos: Vec<u128>,
    processing_nanos: Vec<u128>,
    end_to_end_nanos: Vec<u128>,
}

#[tokio::main]
async fn main() {
    println!("Starting EdgeFlux internal event pipeline");

    let (sender, receiver) = mpsc::channel::<Event>(CHANNEL_CAPACITY);

    let producer_handle = tokio::spawn(async move {
        run_producer(sender).await;
    });

    let consumer_handle = tokio::spawn(async move {
        run_consumer(receiver).await
    });

    producer_handle.await.expect("producer task failed");

    let mut metrics = consumer_handle.await.expect("consumer task failed");

    print_metrics(&mut metrics);

    println!("Pipeline finished");
}

async fn run_producer(sender: mpsc::Sender<Event>) {
    for event_id in 1..=EVENT_COUNT {
        let created_at = Instant::now();

        let event = Event {
            id: event_id,
            machine_id: 101,
            temperature: 70.0 + ((event_id % 100) as f64 * 0.1),
            created_at,
            queued_at: Instant::now(),
        };

        sender.send(event).await.expect("failed to send event");
    }
}

async fn run_consumer(mut receiver: mpsc::Receiver<Event>) -> Metrics {
    let mut metrics = Metrics {
        queue_wait_nanos: Vec::with_capacity(EVENT_COUNT as usize),
        processing_nanos: Vec::with_capacity(EVENT_COUNT as usize),
        end_to_end_nanos: Vec::with_capacity(EVENT_COUNT as usize),
    };

    while let Some(event) = receiver.recv().await {
        let dequeued_at = Instant::now();

        let queue_wait = dequeued_at.duration_since(event.queued_at);

        let processing_start = Instant::now();

        process_event(&event);

        let processing_end = Instant::now();

        let processing_time = processing_end.duration_since(processing_start);

        let end_to_end = processing_end.duration_since(event.created_at);

        metrics.queue_wait_nanos.push(queue_wait.as_nanos());
        metrics.processing_nanos.push(processing_time.as_nanos());
        metrics.end_to_end_nanos.push(end_to_end.as_nanos());
    }

    metrics
}

fn process_event(event: &Event) {
    let _is_hot = event.temperature > 75.0;
    let _event_identity = event.id + event.machine_id as u64;

    // Do not print per event in a benchmark hot path.
}

fn print_metrics(metrics: &mut Metrics) {
    println!();
    println!("Pipeline Metrics");
    println!("Events processed: {}", metrics.end_to_end_nanos.len());

    print_latency_group("Queue wait", &mut metrics.queue_wait_nanos);
    print_latency_group("Processing", &mut metrics.processing_nanos);
    print_latency_group("End-to-end", &mut metrics.end_to_end_nanos);
}

fn print_latency_group(label: &str, values: &mut Vec<u128>) {
    values.sort();

    let count = values.len();

    if count == 0 {
        println!("{}: no data", label);
        return;
    }

    let min = values[0];
    let max = values[count - 1];
    let total: u128 = values.iter().sum();
    let avg = total / count as u128;
    let p50 = percentile(values, 50.0);
    let p95 = percentile(values, 95.0);
    let p99 = percentile(values, 99.0);

    println!(
        "{} latency | min: {:.3} µs | avg: {:.3} µs | p50: {:.3} µs | p95: {:.3} µs | p99: {:.3} µs | max: {:.3} µs",
        label,
        min as f64 / 1000.0,
        avg as f64 / 1000.0,
        p50 as f64 / 1000.0,
        p95 as f64 / 1000.0,
        p99 as f64 / 1000.0,
        max as f64 / 1000.0
    );
}

fn percentile(sorted_values: &[u128], percentile_value: f64) -> u128 {
    let index = ((percentile_value / 100.0) * (sorted_values.len() as f64 - 1.0)).round() as usize;
    sorted_values[index]
}
```

---

## 9. How to Run

Run in debug mode first:

```bash
cargo run
```

Then run in release mode:

```bash
cargo run --release
```

Release mode is important for performance measurements.

---

## 10. Expected Output

Your output will vary.

Example:

```text
Starting EdgeFlux internal event pipeline

Pipeline Metrics
Events processed: 10000
Queue wait latency | min: 0.125 µs | avg: 85.200 µs | p50: 70.500 µs | p95: 210.300 µs | p99: 420.900 µs | max: 900.000 µs
Processing latency | min: 0.020 µs | avg: 0.040 µs | p50: 0.030 µs | p95: 0.080 µs | p99: 0.120 µs | max: 2.000 µs
End-to-end latency | min: 0.300 µs | avg: 90.100 µs | p50: 75.000 µs | p95: 220.000 µs | p99: 435.000 µs | max: 920.000 µs
Pipeline finished
```

Your values may be different depending on your machine and runtime behavior.

That is normal.

---

## 11. What This Code Teaches

This code teaches the first realistic event pipeline pattern:

```text
producer creates event
        ↓
producer sends event into bounded channel
        ↓
consumer receives event
        ↓
consumer measures queue wait
        ↓
consumer processes event
        ↓
consumer records latency metrics
        ↓
summary prints p50/p95/p99
```

This is much closer to real system thinking.

---

## 12. Why We Use Numeric Machine ID

Earlier, we used:

```rust
machine_id: String
```

In this step, we use:

```rust
machine_id: u32
```

Why?

Because a `String` may allocate memory.

A numeric ID is compact and cheap.

In production, we can map:

```text
101 = press_01
102 = cnc_01
103 = welding_01
```

This is common in low-latency systems.

Human-readable names can stay in configuration or metadata.

The hot path can use compact numeric IDs.

---

## 13. Why We Use Bounded Tokio Channel

This line creates the bounded channel:

```rust
let (sender, receiver) = mpsc::channel::<Event>(CHANNEL_CAPACITY);
```

If the channel reaches capacity, this line waits:

```rust
sender.send(event).await
```

That waiting is backpressure.

Backpressure is good because it prevents unlimited queue growth.

But it also means producer latency can increase when the consumer is slow.

That is a trade-off.

---

## 14. What Is Queue Wait Here?

Queue wait is measured as:

```text
dequeued_at - queued_at
```

In code:

```rust
let queue_wait = dequeued_at.duration_since(event.queued_at);
```

This tells us how long the event waited inside the channel before processing.

This is very important.

In many systems, queue wait is a major contributor to p99 latency.

---

## 15. What Is Processing Latency Here?

Processing latency is measured as:

```text
processing_end - processing_start
```

Right now, processing is very small.

Later, it may include:

```text
rule checks
value transformation
alert detection
aggregation
publishing preparation
```

---

## 16. What Is End-to-End Latency Here?

End-to-end latency is measured as:

```text
processing_end - event.created_at
```

This includes:

```text
event creation
channel send
queue wait
processing
```

In a full system, end-to-end may include network receive and publishing too.

---

## 17. Why We Do Not Print Every Event

Printing per event is slow.

If we print every event, our benchmark measures terminal output overhead more than pipeline latency.

Correct benchmark style:

```text
do hot-path work
collect numbers
print summary
```

Bad benchmark style:

```text
print every event
```

---

## 18. Important Limitation

This is still a learning pipeline.

Limitations:

```text
producer and consumer run inside one process
events are generated internally
no real TCP ingestion yet
no binary protocol integration yet
uses Tokio mpsc, not custom ring buffer
does not measure producer backpressure time separately
does not handle shutdown signals
does not publish output
```

That is okay.

The goal is to learn the internal pipeline shape.

---

## 19. How to Observe Backpressure

To simulate slow processing, add this inside `process_event`:

```rust
std::thread::sleep(std::time::Duration::from_micros(50));
```

This is a blocking sleep.

It is okay only for learning what slow processing does.

After adding this delay, observe:

```text
Queue wait p95
Queue wait p99
End-to-end p99
```

They should increase.

This shows how slow consumers create tail latency.

---

## 20. Common Beginner Mistakes

### Mistake 1

```text
Thinking channel means automatically low latency.
```

A channel is useful, but it can still add queue wait.

### Mistake 2

```text
Ignoring queue wait.
```

Queue wait may be larger than processing time.

### Mistake 3

```text
Using unbounded queues because they are easier.
```

Unbounded queues can hide overload.

### Mistake 4

```text
Printing inside hot path.
```

This destroys benchmark quality.

### Mistake 5

```text
Only measuring average latency.
```

Always inspect p50, p95, p99, and max.

---

## 21. Professional Interpretation

If output shows:

```text
Processing p99 = 0.2 µs
Queue wait p99 = 500 µs
End-to-end p99 = 510 µs
```

Then the problem is not processing.

The problem is queue waiting.

If output shows:

```text
Processing p99 = 2 ms
Queue wait p99 = 50 µs
End-to-end p99 = 2.1 ms
```

Then processing is the bottleneck.

This is why stage-wise metrics matter.

---

## 22. EdgeFlux-Lite Architecture Progress

We now have:

```text
Producer
        ↓
Bounded channel
        ↓
Consumer
        ↓
Metrics
```

Later this becomes:

```text
TCP / Modbus / OPC UA adapter
        ↓
Binary decoder
        ↓
Bounded internal event channel
        ↓
Processor
        ↓
Publisher
        ↓
Metrics dashboard
```

This is the skeleton of EdgeFlux-Lite.

---

## 23. Mini Practice Tasks

### Task 1

Change:

```rust
const EVENT_COUNT: u64 = 100_000;
```

Run in release mode:

```bash
cargo run --release
```

Observe p99.

### Task 2

Change channel capacity:

```rust
const CHANNEL_CAPACITY: usize = 10;
```

Run again.

Observe queue wait p99.

### Task 3

Change channel capacity:

```rust
const CHANNEL_CAPACITY: usize = 10_000;
```

Run again.

Compare with capacity 10.

### Task 4

Add artificial processing delay:

```rust
std::thread::sleep(std::time::Duration::from_micros(20));
```

Observe how p99 changes.

### Task 5

Add a new metric vector:

```text
producer_send_wait_nanos
```

Measure how long `sender.send(event).await` takes.

This will show producer backpressure time.

---

## 24. LinkedIn Learning Note

Later, you can convert this into a LinkedIn post:

```text
In EdgeFlux-Lite, I built the first internal event pipeline.

The pipeline uses:
- producer task
- bounded channel
- consumer task
- queue wait measurement
- processing latency measurement
- p50/p95/p99 metrics

Key learning:
Low latency is not just processing speed.

Queue wait time can dominate p99 latency.

That is why stage-wise measurement is essential.
```

---

## 25. Key Takeaways

- An internal event pipeline connects system stages.
- A bounded channel acts as a queue with capacity limit.
- Bounded channels help prevent unlimited memory growth.
- Backpressure happens when the channel is full.
- Queue wait time is a major latency metric.
- Processing time and queue wait time must be measured separately.
- p99 helps reveal tail delays.
- Numeric IDs are better than strings in hot paths.
- Printing per event damages benchmark quality.
- Stage-wise metrics make bottlenecks visible.

---

## 26. What Comes Next

In Step 16, we will learn:

```text
Add Modbus TCP simulator
```

We will not connect to real PLCs yet.

We will simulate industrial data safely and feed it into the pipeline.
