# Step 9: Understanding Queues

## 1. Learning Goal

By the end of this step, you should understand what a queue is and why queues are important in event-driven low-latency systems.

In **EdgeFlux-Lite**, queues will help us separate:

```text
event ingestion
event processing
event publishing
```

But queues also introduce waiting time.

So a low-latency system designer must understand queues deeply.

---

## 2. Simple Explanation

A queue is a data structure where items wait in order.

The first item added is usually the first item removed.

This is called:

```text
FIFO
```

FIFO means:

```text
First In, First Out
```

Example:

```text
Event 1 enters first
Event 2 enters second
Event 3 enters third
```

They should be processed in the same order:

```text
Event 1 processed first
Event 2 processed second
Event 3 processed third
```

---

## 3. Real-World Analogy

Think of a queue at a bank counter.

```text
Person 1 arrives
Person 2 arrives
Person 3 arrives
```

The bank officer serves:

```text
Person 1 first
Person 2 second
Person 3 third
```

If the counter is slow, the queue grows.

If the queue grows, waiting time increases.

This is exactly what happens in software systems.

---

## 4. Why Queues Are Used

Queues help separate different parts of a system.

Example without queue:

```text
Receive event
        ↓
Process event immediately
        ↓
Publish event
```

If processing is slow, receiving also becomes slow.

With queue:

```text
Receive event
        ↓
Put event into queue
        ↓
Processor takes event from queue
        ↓
Publish event
```

Now the receiver can quickly accept events and hand them off.

This separation is useful.

But the event may wait inside the queue.

That waiting time becomes queue latency.

---

## 5. Queue in EdgeFlux-Lite

A future EdgeFlux-Lite pipeline may look like this:

```text
TCP / Protocol Adapter
        ↓
Ingestion Queue
        ↓
Decoder
        ↓
Processing Queue
        ↓
Rule Processor
        ↓
Publishing Queue
        ↓
MQTT / WebSocket / Database
```

Each queue can help organize the system.

But each queue can also add delay.

So we must measure queue wait time.

---

## 6. Queue Wait Latency

Queue wait latency means:

> How long an event waits inside the queue before being processed.

Example:

```text
Event enters queue at: 1000 µs
Event leaves queue at: 1400 µs
```

Queue wait latency:

```text
400 µs
```

In low-latency systems, queue wait time is very important.

A system may have fast processing but still poor latency because events wait too long in queues.

---

## 7. Producer and Consumer

Queues usually involve two roles:

```text
Producer
Consumer
```

### Producer

The producer creates or receives events and puts them into the queue.

Example:

```text
TCP server receives machine event
```

### Consumer

The consumer takes events from the queue and processes them.

Example:

```text
Event processor reads machine event and applies rules
```

Simple view:

```text
Producer
   ↓
Queue
   ↓
Consumer
```

---

## 8. What Happens If Producer Is Faster?

If the producer is faster than the consumer, the queue grows.

Example:

```text
Producer adds 1000 events/second
Consumer processes 500 events/second
```

Then every second, 500 extra events remain in the queue.

The queue gets bigger and latency increases.

This is dangerous.

---

## 9. What Happens If Consumer Is Faster?

If the consumer is faster than the producer, the queue stays small.

Example:

```text
Producer adds 500 events/second
Consumer processes 1000 events/second
```

The consumer can keep up.

Queue wait latency remains low.

---

## 10. Important Low-Latency Rule

A queue is useful, but it is not free.

A queue can add:

```text
waiting time
memory usage
synchronization overhead
cache effects
backpressure complexity
```

In low-latency systems, we do not add queues randomly.

We add queues only when they improve system design.

---

## 11. Rust Code: Simple Queue with VecDeque

Rust provides `VecDeque`.

`VecDeque` is a double-ended queue.

For now, we will use it as a simple FIFO queue.

Create a new Rust project:

```bash
cargo new edgeflux_queue_basics
cd edgeflux_queue_basics
```

Replace:

```text
src/main.rs
```

with this code:

```rust
// Bring VecDeque into the program so we can use a queue.
use std::collections::VecDeque;

// Define a simple event structure.
#[derive(Debug)]
struct Event {
    // Store the event id so we can identify each event.
    id: u64,

    // Store the machine id to represent the event source.
    machine_id: String,

    // Store temperature as sample machine data.
    temperature: f64,
}

// Start the main function where the program begins.
fn main() {
    // Create an empty queue that will store Event values.
    let mut queue: VecDeque<Event> = VecDeque::new();

    // Create the first event.
    let event_1 = Event {
        id: 1,
        machine_id: String::from("press_01"),
        temperature: 70.5,
    };

    // Create the second event.
    let event_2 = Event {
        id: 2,
        machine_id: String::from("press_01"),
        temperature: 71.0,
    };

    // Create the third event.
    let event_3 = Event {
        id: 3,
        machine_id: String::from("press_01"),
        temperature: 71.5,
    };

    // Add the first event to the back of the queue.
    queue.push_back(event_1);

    // Add the second event to the back of the queue.
    queue.push_back(event_2);

    // Add the third event to the back of the queue.
    queue.push_back(event_3);

    // Print how many events are waiting in the queue.
    println!("Queue length after adding events: {}", queue.len());

    // Process events while the queue still has items.
    while let Some(event) = queue.pop_front() {
        // Print the event that is removed from the front of the queue.
        println!("Processing event: {:?}", event);

        // Print how many events remain in the queue.
        println!("Remaining queue length: {}", queue.len());
    }

    // Print final message after all events are processed.
    println!("All events processed");
}
```

---

## 12. Expected Output

Your output should look similar to this:

```text
Queue length after adding events: 3
Processing event: Event { id: 1, machine_id: "press_01", temperature: 70.5 }
Remaining queue length: 2
Processing event: Event { id: 2, machine_id: "press_01", temperature: 71.0 }
Remaining queue length: 1
Processing event: Event { id: 3, machine_id: "press_01", temperature: 71.5 }
Remaining queue length: 0
All events processed
```

Notice that events are processed in the same order they were added.

That is FIFO behavior.

---

## 13. Line-by-Line Explanation

```rust
use std::collections::VecDeque;
```

This imports `VecDeque`.

`VecDeque` lets us push items at the back and pop items from the front.

That makes it useful as a queue.

---

```rust
#[derive(Debug)]
```

This allows Rust to print the `Event` structure using `{:?}`.

Without this, `println!("{:?}", event)` will not work.

---

```rust
struct Event {
```

This defines a custom data type named `Event`.

This helps us represent machine telemetry in a structured way.

---

```rust
id: u64,
```

This stores the event number.

---

```rust
machine_id: String,
```

This stores which machine produced the event.

---

```rust
temperature: f64,
```

This stores the temperature reading.

---

```rust
let mut queue: VecDeque<Event> = VecDeque::new();
```

This creates an empty queue.

`mut` is needed because we will add and remove events.

---

```rust
queue.push_back(event_1);
```

This adds `event_1` to the back of the queue.

---

```rust
while let Some(event) = queue.pop_front() {
```

This removes one event from the front of the queue.

If there is an event, the loop continues.

If the queue is empty, the loop stops.

---

```rust
println!("Processing event: {:?}", event);
```

This prints the event being processed.

---

## 14. Why This Queue Is Not Enough for Final EdgeFlux-Lite

This simple queue is good for learning.

But it is not the final low-latency queue design.

Why?

```text
It is single-threaded.
It does not handle concurrent producer and consumer.
It uses String, which allocates memory.
It does not measure wait time.
It is not lock-free.
```

That is okay.

We are learning the idea first.

Later, we will learn:

```text
multi-threaded queues
channels
bounded queues
lock-free queues
ring buffers
backpressure
queue depth metrics
```

---

## 15. Queue Depth

Queue depth means:

> How many items are currently waiting in the queue.

In code:

```rust
queue.len()
```

If queue depth is increasing continuously, it usually means the consumer cannot keep up.

Example:

```text
Time 1: queue depth = 10
Time 2: queue depth = 100
Time 3: queue depth = 1000
Time 4: queue depth = 10000
```

This is a warning sign.

It means latency is probably increasing.

---

## 16. Why Queue Depth Matters for Low Latency

If an event is at the back of a long queue, it waits longer.

Example:

```text
Queue has 10 events
Consumer processes 1 event per millisecond
New event waits around 10 milliseconds
```

If queue has 10,000 events:

```text
New event may wait around 10,000 milliseconds
```

That is 10 seconds.

So queue depth directly affects latency.

---

## 17. Bounded vs Unbounded Queue

### Unbounded Queue

An unbounded queue can grow without a fixed limit.

Problem:

```text
If producer is too fast, memory usage can grow badly.
```

### Bounded Queue

A bounded queue has a maximum size.

Example:

```text
Queue capacity = 10,000 events
```

If the queue is full, the system must decide what to do.

Options:

```text
block producer
drop event
apply backpressure
use overflow buffer
reject connection
```

In production systems, bounded queues are safer.

---

## 18. Backpressure

Backpressure means:

> The system tells the producer to slow down when consumers cannot keep up.

Real-world analogy:

```text
A water pipe is full, so pressure pushes back.
```

Software example:

```text
Queue is full
        ↓
Producer cannot add more events freely
        ↓
Producer slows down or drops data based on policy
```

Backpressure is essential for production-grade event systems.

We will study it properly later.

---

## 19. EdgeFlux-Lite Design Lesson

A queue lets us separate ingestion and processing.

Without queue:

```text
TCP receive waits for processing
```

With queue:

```text
TCP receive quickly hands event to queue
Processor works separately
```

But queue wait time must be measured.

Future EdgeFlux-Lite metrics:

```text
ingestion_queue_depth
processing_queue_depth
publishing_queue_depth
queue_wait_p50
queue_wait_p95
queue_wait_p99
dropped_events
```

This makes the project look like a serious low-latency system.

---

## 20. Common Beginner Mistakes

### Mistake 1

```text
Adding queues everywhere.
```

Too many queues can increase latency and complexity.

---

### Mistake 2

```text
Ignoring queue depth.
```

Queue depth tells us if the system is falling behind.

---

### Mistake 3

```text
Using unbounded queues blindly.
```

Unbounded queues can hide overload until memory becomes a problem.

---

### Mistake 4

```text
Thinking queue means faster.
```

A queue does not automatically make a system faster.

It changes how work is organized.

---

## 21. Mini Practice Tasks

### Task 1

Add two more events to the queue.

Observe whether processing order remains the same.

---

### Task 2

Print queue length before every `pop_front()`.

Observe how queue depth decreases.

---

### Task 3

Change the event structure to include:

```rust
vibration: f64
```

Create events with vibration values and print them.

---

### Task 4

Create 100 events using a loop instead of manually creating three events.

Hint:

```rust
for id in 1..=100 {
    // create event
    // push into queue
}
```

---

## 22. LinkedIn Learning Note

Later, you can convert this into a LinkedIn post:

```text
In EdgeFlux-Lite, I am now introducing queues into the event pipeline.

A queue helps separate ingestion from processing, but it is not free.

It introduces queue wait time.

That is why a low-latency system must track:
- queue depth
- queue wait p50
- queue wait p95
- queue wait p99
- dropped events
- backpressure behavior

Low latency is not only about fast code.
It is also about controlling waiting.
```

---

## 23. Key Takeaways

- A queue stores items waiting to be processed.
- FIFO means first in, first out.
- Queues separate producers and consumers.
- Queues help organize event-driven systems.
- Queues can add waiting time.
- Queue depth is a key low-latency metric.
- If the producer is faster than the consumer, queue depth grows.
- Bounded queues are safer than unbounded queues in production.
- Backpressure helps control overload.
- EdgeFlux-Lite will use queues carefully and measure queue wait latency.

---

## 24. What Comes Next

In Step 10, we will learn:

```text
Build a simple queue-based pipeline
```

We will connect the idea of events and queues into a small pipeline:

```text
Generate event
        ↓
Put into queue
        ↓
Process event
        ↓
Print result
```

This will be the first simple version of the EdgeFlux-Lite internal pipeline.
