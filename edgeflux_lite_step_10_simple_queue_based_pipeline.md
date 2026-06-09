# Step 10: Build a Simple Queue-Based Pipeline

## 1. Learning Goal

By the end of this step, you should understand how a simple event pipeline works using a queue.

In Step 9, we learned what a queue is.

In this step, we will connect multiple concepts:

```text
Generate event
        ↓
Put event into queue
        ↓
Take event from queue
        ↓
Process event
        ↓
Measure queue wait time
```

This is the first small internal version of the **EdgeFlux-Lite event pipeline**.

---

## 2. Simple Explanation

A pipeline is a sequence of stages.

Each stage does one specific job.

Example:

```text
Stage 1: Create event
Stage 2: Store event in queue
Stage 3: Process event
Stage 4: Print result
```

A queue-based pipeline uses a queue between stages.

This helps separate event creation from event processing.

---

## 3. Real-World Analogy

Think of a factory assembly line.

```text
Raw material arrives
        ↓
Placed on conveyor
        ↓
Worker picks item
        ↓
Worker processes item
        ↓
Finished output
```

The conveyor acts like a queue.

Items wait on the conveyor until a worker processes them.

In software:

```text
Event generator = raw material source
Queue = conveyor
Processor = worker
Output = processed event
```

---

## 4. Why Pipelines Matter

Real-time systems are usually not one big function.

They are built as stages.

Example EdgeFlux-Lite future pipeline:

```text
TCP ingestion
        ↓
Frame decoder
        ↓
Event parser
        ↓
Internal queue
        ↓
Rule processor
        ↓
Publisher
```

Each stage has a clear responsibility.

This makes the system easier to understand, test, measure, and optimize.

---

## 5. Hot Path Reminder

The hot path is the main event flow.

In this step, the hot path is:

```text
Create event
        ↓
Push to queue
        ↓
Pop from queue
        ↓
Process event
```

In real low-latency systems, the hot path must avoid unnecessary delay.

So we will measure how long events wait inside the queue.

---

## 6. What Is Queue Wait Time?

Queue wait time means:

```text
time when event leaves queue - time when event enters queue
```

Example:

```text
Event enters queue at: 1000 µs
Event leaves queue at: 1400 µs
Queue wait time: 400 µs
```

In this step, each event will store:

```text
created_at
queued_at
```

Then when the event is popped from the queue, we calculate:

```text
queue wait time
```

---

## 7. What We Will Build

We will build a single-threaded pipeline:

```text
Generate 10 events
        ↓
Push all events into queue
        ↓
Pop events one by one
        ↓
Process each event
        ↓
Print queue wait time
```

Important:

This is still not a production pipeline.

It is a learning pipeline.

Later, we will make it more realistic with:

```text
producer thread
consumer thread
channels
bounded queues
async runtime
lock-free queues
ring buffers
```

---

## 8. Project Setup

Create a new Rust project:

```bash
cargo new edgeflux_queue_pipeline
cd edgeflux_queue_pipeline
```

Replace:

```text
src/main.rs
```

with the code below.

---

## 9. Rust Code

```rust
// Bring VecDeque into the program so we can create a FIFO queue.
use std::collections::VecDeque;

// Bring Instant into the program so we can measure elapsed time.
use std::time::Instant;

// Define how many events this learning pipeline should create.
const EVENT_COUNT: u64 = 10;

// Define the event structure used inside the pipeline.
#[derive(Debug)]
struct Event {
    // Store a unique event id.
    id: u64,

    // Store the machine name that produced the event.
    machine_id: String,

    // Store simulated temperature value.
    temperature: f64,

    // Store the time when the event was created.
    created_at: Instant,

    // Store the time when the event was pushed into the queue.
    queued_at: Instant,
}

// Start the program.
fn main() {
    // Create an empty FIFO queue to hold events.
    let mut queue: VecDeque<Event> = VecDeque::new();

    // Generate events and push them into the queue.
    for event_id in 1..=EVENT_COUNT {
        // Create one event.
        let event = create_event(event_id);

        // Push the event into the queue.
        queue.push_back(event);

        // Print current queue depth after adding the event.
        println!("Event {} added. Queue depth: {}", event_id, queue.len());
    }

    // Print a separator before processing starts.
    println!();
    println!("Starting event processing...");
    println!();

    // Process events until the queue becomes empty.
    while let Some(event) = queue.pop_front() {
        // Process the event that came from the front of the queue.
        process_event(event, queue.len());
    }

    // Print final message after all events are processed.
    println!();
    println!("Pipeline finished. All events processed.");
}

// Define a function that creates one event.
fn create_event(event_id: u64) -> Event {
    // Capture the time when the event is created.
    let created_at = Instant::now();

    // Capture the time when the event is going into the queue.
    let queued_at = Instant::now();

    // Create and return an Event value.
    Event {
        // Assign the event id.
        id: event_id,

        // Assign a sample machine id.
        machine_id: String::from("press_01"),

        // Create a simulated changing temperature value.
        temperature: 70.0 + (event_id as f64 * 0.2),

        // Store creation timestamp.
        created_at,

        // Store queue insertion timestamp.
        queued_at,
    }
}

// Define a function that processes one event.
fn process_event(event: Event, remaining_queue_depth: usize) {
    // Capture the time when the event is removed from the queue.
    let dequeued_at = Instant::now();

    // Calculate how long the event waited inside the queue.
    let queue_wait_time = dequeued_at.duration_since(event.queued_at);

    // Calculate how long it has been since the event was created.
    let age_since_creation = dequeued_at.duration_since(event.created_at);

    // Print which event is being processed.
    println!(
        "Processing event_id={}, machine_id={}, temperature={:.1}",
        event.id,
        event.machine_id,
        event.temperature
    );

    // Print how long the event waited in queue.
    println!("Queue wait time: {:?}", queue_wait_time);

    // Print how old the event is since creation.
    println!("Age since creation: {:?}", age_since_creation);

    // Print remaining queue depth.
    println!("Remaining queue depth: {}", remaining_queue_depth);

    // Print a blank line to make output easier to read.
    println!();
}
```

---

## 10. Expected Output

Your output will look similar to this:

```text
Event 1 added. Queue depth: 1
Event 2 added. Queue depth: 2
Event 3 added. Queue depth: 3
...
Event 10 added. Queue depth: 10

Starting event processing...

Processing event_id=1, machine_id=press_01, temperature=70.2
Queue wait time: 50.125µs
Age since creation: 50.250µs
Remaining queue depth: 9

Processing event_id=2, machine_id=press_01, temperature=70.4
Queue wait time: 45.000µs
Age since creation: 45.100µs
Remaining queue depth: 8

...
Pipeline finished. All events processed.
```

Your exact timing values will be different.

That is normal.

---

## 11. What This Code Teaches

This code teaches the first internal pipeline pattern:

```text
create event
store timestamp
push to queue
pop from queue
measure queue wait time
process event
```

This is a major low-latency system idea.

We are no longer only receiving messages.

We are starting to design an internal event flow.

---

## 12. Line-by-Line Explanation

```rust
use std::collections::VecDeque;
```

This imports `VecDeque`, which we use as a FIFO queue.

---

```rust
use std::time::Instant;
```

This imports `Instant`, which is used to measure elapsed time inside the same process.

`Instant` is better than `SystemTime` for internal duration measurement.

---

```rust
const EVENT_COUNT: u64 = 10;
```

This defines how many events we will create.

We keep it small so the output is easy to understand.

---

```rust
#[derive(Debug)]
struct Event {
```

This defines a structured event.

`#[derive(Debug)]` allows printing the event if needed.

---

```rust
created_at: Instant,
queued_at: Instant,
```

These fields store measurement timestamps.

`created_at` records when the event was created.

`queued_at` records when the event entered the queue.

---

```rust
let mut queue: VecDeque<Event> = VecDeque::new();
```

This creates an empty event queue.

`mut` is required because we will push and pop events.

---

```rust
for event_id in 1..=EVENT_COUNT {
```

This loop generates events from 1 to 10.

---

```rust
let event = create_event(event_id);
```

This creates one event using a helper function.

---

```rust
queue.push_back(event);
```

This pushes the event to the back of the queue.

---

```rust
while let Some(event) = queue.pop_front() {
```

This removes events from the front of the queue until the queue is empty.

This gives FIFO behavior.

---

```rust
process_event(event, queue.len());
```

This sends the event to the processing function.

It also passes the remaining queue depth.

---

```rust
let dequeued_at = Instant::now();
```

This captures the time when the event leaves the queue.

---

```rust
let queue_wait_time = dequeued_at.duration_since(event.queued_at);
```

This calculates how long the event waited inside the queue.

---

```rust
let age_since_creation = dequeued_at.duration_since(event.created_at);
```

This calculates how long it has been since the event was created.

---

## 13. Why We Use Instant Here

In Step 7 and Step 8, we used `SystemTime` because timestamps had to move between different processes.

In this step, everything happens inside one process.

So we use:

```text
Instant
```

`Instant` is better for measuring elapsed time inside one program.

It is less affected by system clock changes.

---

## 14. Important Observation

In this simple program, we first create all events, then process them.

That means earlier events and later events may have different queue wait times.

This teaches that waiting time depends on:

```text
when event entered queue
when processing started
how many events were ahead
how fast consumer processes events
```

In real systems, queue wait time is one of the biggest causes of tail latency.

---

## 15. Adding Artificial Slow Processing

To understand queue buildup better, you can add a small delay inside `process_event`.

Add this at the start of `process_event` after `dequeued_at`:

```rust
std::thread::sleep(std::time::Duration::from_millis(5));
```

This simulates slow processing.

Then run again.

Observe:

```text
Does queue wait time increase?
Do later events wait longer?
```

This is how slow consumers create latency.

---

## 16. Why Queue Wait Time Matters More Than It Looks

Suppose each event processing takes 1 millisecond.

If 100 events are already waiting, the last event may wait around:

```text
100 milliseconds
```

If 10,000 events are waiting, the last event may wait around:

```text
10 seconds
```

This is why queue depth and queue wait latency are critical.

---

## 17. EdgeFlux-Lite Design Lesson

In EdgeFlux-Lite, a queue is not only a storage area.

It is a measurement point.

Future queue metrics:

```text
queue_depth_current
queue_depth_max
queue_wait_p50
queue_wait_p95
queue_wait_p99
queue_wait_max
events_dropped
```

A strong low-latency project does not hide queue behavior.

It exposes and measures queue behavior.

---

## 18. Common Beginner Mistakes

### Mistake 1

```text
Only measuring processing time.
```

Processing time is not enough.

Queue wait time can be bigger than processing time.

---

### Mistake 2

```text
Thinking queue means better performance.
```

A queue improves structure, not automatically performance.

---

### Mistake 3

```text
Not tracking queue depth.
```

Queue depth tells whether the system is falling behind.

---

### Mistake 4

```text
Using many queues without measurement.
```

Each queue can add latency.

Use queues carefully.

---

## 19. Mini Practice Tasks

### Task 1

Change event count:

```rust
const EVENT_COUNT: u64 = 100;
```

Run again.

Observe queue wait time.

---

### Task 2

Add artificial processing delay:

```rust
std::thread::sleep(std::time::Duration::from_millis(2));
```

Run again.

Observe what changes.

---

### Task 3

Add one more event field:

```rust
vibration: f64
```

Print vibration during processing.

---

### Task 4

Track maximum queue wait time manually.

Hint:

Store all queue wait values in a vector and calculate max at the end.

We will do this more formally in later steps.

---

## 20. LinkedIn Learning Note

Later, you can convert this into a LinkedIn post:

```text
In EdgeFlux-Lite, I built the first queue-based event pipeline.

The pipeline now tracks queue wait time for each event.

This is important because latency is not only processing time.

Events can spend significant time waiting before they are processed.

Low-latency design means measuring:
- processing time
- queue wait time
- queue depth
- p50/p95/p99 behavior
```

---

## 21. Key Takeaways

- A pipeline is a sequence of processing stages.
- A queue can connect pipeline stages.
- Queue wait time is the time an event spends waiting inside the queue.
- Queue depth affects latency.
- Slow processing causes queue buildup.
- Queue wait time can be worse than processing time.
- `Instant` is good for measuring elapsed time inside one process.
- EdgeFlux-Lite must measure queue behavior, not just message receive latency.

---

## 22. What Comes Next

In Step 11, we will learn:

```text
Async Rust with Tokio
```

We will understand why async exists, how it differs from normal blocking code, and why it matters for network-heavy systems like EdgeFlux-Lite.
