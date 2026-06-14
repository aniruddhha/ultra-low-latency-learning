# Step 17: Add a Publisher Layer

## 1. Learning Goal

By the end of this step, you should understand how to add a publisher layer after the real-time processor.

This step answers an important production question:

```text
Where should database writes, REST API calls, MQTT publishing, and WebSocket publishing go?
```

They should not directly block the hot path.

Instead, the processor should hand off output work to separate bounded queues.

---

## 2. Current Pipeline

In Step 16, our pipeline looked like this:

```text
Modbus-style simulator
        ↓
Register decoder
        ↓
Internal bounded channel
        ↓
Processor
        ↓
Metrics
```

Now we will expand it:

```text
Modbus-style simulator
        ↓
Register decoder
        ↓
Internal bounded channel
        ↓
Processor
        ↓
Publisher queues
        ├── DB writer worker
        ├── REST output worker
        └── Live output worker
```

This is closer to real production architecture.

---

## 3. Why Add Publisher Queues?

A processor should make fast decisions.

It should not wait for slow external systems.

Slow systems include:

```text
database
REST API
cloud service
MQTT broker
WebSocket client
file system
email service
```

If the processor waits for them directly, then:

```text
external delay becomes hot-path delay
```

That damages p99 latency.

---

## 4. Bad Design

Bad design:

```text
Receive event
        ↓
Process event
        ↓
Insert into database
        ↓
Call REST API
        ↓
Publish to dashboard
        ↓
Process next event
```

Problem:

```text
database may be slow
REST API may timeout
network may fail
dashboard client may disconnect
external service may rate-limit
```

The processor becomes dependent on external systems.

That is dangerous for low-latency design.

---

## 5. Better Design

Better design:

```text
Receive event
        ↓
Process event quickly
        ↓
Send DB work to DB queue
        ↓
Send REST work to REST queue
        ↓
Send live update to live queue
        ↓
Immediately continue
```

Then separate workers handle slower work:

```text
DB writer worker
REST caller worker
Live publisher worker
```

This keeps the core pipeline predictable.

---

## 6. Important Concept: Hot Path vs Output Path

### Hot path

The hot path is the critical path that every event must pass through.

For EdgeFlux-Lite:

```text
decode event
process event
detect alert
handoff outputs
```

This path must be fast and predictable.

### Output path

The output path handles side effects:

```text
database writes
REST API calls
MQTT publish
WebSocket broadcast
logs
```

This path can be slower, retried, batched, or rate-limited.

---

## 7. What We Will Build

We will build a Rust program with:

```text
1. Simulated telemetry producer
2. Processor task
3. DB publisher queue
4. REST publisher queue
5. Live publisher queue
6. Separate worker task for each output
7. Pipeline latency metrics
```

This version will simulate DB/REST/live publishing using async sleep.

We will not connect to a real database or real REST API yet.

---

## 8. Project Setup

Create a new Rust project:

```bash
cargo new edgeflux_publisher_layer
cd edgeflux_publisher_layer
```

Open `Cargo.toml` and add Tokio:

```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

Replace `src/main.rs` with the code below.

---

## 9. Rust Code: Pipeline with Publisher Layer

```rust
use std::time::{Duration, Instant};
use tokio::sync::mpsc;

const EVENT_COUNT: u64 = 5_000;
const INPUT_CHANNEL_CAPACITY: usize = 1_000;
const DB_CHANNEL_CAPACITY: usize = 2_000;
const REST_CHANNEL_CAPACITY: usize = 500;
const LIVE_CHANNEL_CAPACITY: usize = 1_000;

const TAG_TEMPERATURE: u32 = 1;
const TAG_STATUS: u32 = 4;

#[derive(Debug, Clone)]
struct TelemetryEvent {
    event_id: u64,
    machine_id: u32,
    tag_id: u32,
    value: f64,
    created_at: Instant,
    queued_at: Instant,
}

#[derive(Debug)]
struct DbWriteRequest {
    event_id: u64,
    machine_id: u32,
    tag_id: u32,
    value: f64,
}

#[derive(Debug)]
struct RestAlertRequest {
    event_id: u64,
    machine_id: u32,
    tag_id: u32,
    value: f64,
    reason_code: u8,
}

#[derive(Debug)]
struct LiveUpdate {
    event_id: u64,
    machine_id: u32,
    tag_id: u32,
    value: f64,
}

struct Metrics {
    hot_path_nanos: Vec<u128>,
    end_to_end_nanos: Vec<u128>,
}

#[tokio::main]
async fn main() {
    println!("Starting EdgeFlux publisher layer demo");

    let (input_sender, input_receiver) = mpsc::channel::<TelemetryEvent>(INPUT_CHANNEL_CAPACITY);

    let (db_sender, db_receiver) = mpsc::channel::<DbWriteRequest>(DB_CHANNEL_CAPACITY);
    let (rest_sender, rest_receiver) = mpsc::channel::<RestAlertRequest>(REST_CHANNEL_CAPACITY);
    let (live_sender, live_receiver) = mpsc::channel::<LiveUpdate>(LIVE_CHANNEL_CAPACITY);

    let producer_handle = tokio::spawn(async move {
        run_producer(input_sender).await;
    });

    let processor_handle = tokio::spawn(async move {
        run_processor(input_receiver, db_sender, rest_sender, live_sender).await
    });

    let db_handle = tokio::spawn(async move {
        run_db_writer(db_receiver).await;
    });

    let rest_handle = tokio::spawn(async move {
        run_rest_worker(rest_receiver).await;
    });

    let live_handle = tokio::spawn(async move {
        run_live_publisher(live_receiver).await;
    });

    producer_handle.await.expect("producer failed");

    let mut metrics = processor_handle.await.expect("processor failed");

    let db_count = db_handle.await.expect("db writer failed");
    let rest_count = rest_handle.await.expect("rest worker failed");
    let live_count = live_handle.await.expect("live publisher failed");

    print_metrics(&mut metrics);

    println!("DB writes handled: {}", db_count);
    println!("REST alerts handled: {}", rest_count);
    println!("Live updates handled: {}", live_count);

    println!("Publisher layer demo finished");
}

async fn run_producer(sender: mpsc::Sender<TelemetryEvent>) {
    for event_id in 1..=EVENT_COUNT {
        let created_at = Instant::now();

        let tag_id = if event_id % 10 == 0 {
            TAG_STATUS
        } else {
            TAG_TEMPERATURE
        };

        let value = if tag_id == TAG_STATUS {
            if event_id % 500 == 0 { 2.0 } else { 1.0 }
        } else {
            70.0 + ((event_id % 100) as f64 * 0.1)
        };

        let event = TelemetryEvent {
            event_id,
            machine_id: 101,
            tag_id,
            value,
            created_at,
            queued_at: Instant::now(),
        };

        sender.send(event).await.expect("failed to send event");
    }
}

async fn run_processor(
    mut input_receiver: mpsc::Receiver<TelemetryEvent>,
    db_sender: mpsc::Sender<DbWriteRequest>,
    rest_sender: mpsc::Sender<RestAlertRequest>,
    live_sender: mpsc::Sender<LiveUpdate>,
) -> Metrics {
    let mut metrics = Metrics {
        hot_path_nanos: Vec::with_capacity(EVENT_COUNT as usize),
        end_to_end_nanos: Vec::with_capacity(EVENT_COUNT as usize),
    };

    while let Some(event) = input_receiver.recv().await {
        let hot_path_start = Instant::now();

        let db_request = DbWriteRequest {
            event_id: event.event_id,
            machine_id: event.machine_id,
            tag_id: event.tag_id,
            value: event.value,
        };

        db_sender
            .send(db_request)
            .await
            .expect("failed to send db request");

        let live_update = LiveUpdate {
            event_id: event.event_id,
            machine_id: event.machine_id,
            tag_id: event.tag_id,
            value: event.value,
        };

        live_sender
            .send(live_update)
            .await
            .expect("failed to send live update");

        if is_alert(&event) {
            let alert_request = RestAlertRequest {
                event_id: event.event_id,
                machine_id: event.machine_id,
                tag_id: event.tag_id,
                value: event.value,
                reason_code: 1,
            };

            rest_sender
                .send(alert_request)
                .await
                .expect("failed to send rest alert");
        }

        let hot_path_end = Instant::now();

        metrics
            .hot_path_nanos
            .push(hot_path_end.duration_since(hot_path_start).as_nanos());

        metrics
            .end_to_end_nanos
            .push(hot_path_end.duration_since(event.created_at).as_nanos());
    }

    metrics
}

fn is_alert(event: &TelemetryEvent) -> bool {
    if event.tag_id == TAG_TEMPERATURE && event.value > 75.0 {
        return true;
    }

    if event.tag_id == TAG_STATUS && event.value == 2.0 {
        return true;
    }

    false
}

async fn run_db_writer(mut receiver: mpsc::Receiver<DbWriteRequest>) -> u64 {
    let mut count = 0_u64;
    let mut batch = Vec::with_capacity(100);

    while let Some(request) = receiver.recv().await {
        batch.push(request);

        if batch.len() >= 100 {
            simulate_db_batch_write(&batch).await;
            count += batch.len() as u64;
            batch.clear();
        }
    }

    if !batch.is_empty() {
        simulate_db_batch_write(&batch).await;
        count += batch.len() as u64;
    }

    count
}

async fn simulate_db_batch_write(batch: &[DbWriteRequest]) {
    let _batch_size = batch.len();

    tokio::time::sleep(Duration::from_millis(2)).await;
}

async fn run_rest_worker(mut receiver: mpsc::Receiver<RestAlertRequest>) -> u64 {
    let mut count = 0_u64;

    while let Some(request) = receiver.recv().await {
        simulate_rest_call(&request).await;
        count += 1;
    }

    count
}

async fn simulate_rest_call(request: &RestAlertRequest) {
    let _event_id = request.event_id;

    tokio::time::sleep(Duration::from_millis(5)).await;
}

async fn run_live_publisher(mut receiver: mpsc::Receiver<LiveUpdate>) -> u64 {
    let mut count = 0_u64;

    while let Some(update) = receiver.recv().await {
        simulate_live_publish(&update).await;
        count += 1;
    }

    count
}

async fn simulate_live_publish(update: &LiveUpdate) {
    let _event_id = update.event_id;

    tokio::time::sleep(Duration::from_micros(100)).await;
}

fn print_metrics(metrics: &mut Metrics) {
    println!();
    println!("Processor Metrics");

    print_latency_group("Hot-path processor", &mut metrics.hot_path_nanos);
    print_latency_group("Processor end-to-end", &mut metrics.end_to_end_nanos);
}

fn print_latency_group(label: &str, values: &mut Vec<u128>) {
    values.sort();

    if values.is_empty() {
        println!("{}: no data", label);
        return;
    }

    let count = values.len();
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

## 10. How to Run

Run in debug mode first:

```bash
cargo run
```

Then run in release mode:

```bash
cargo run --release
```

Release mode gives more realistic performance.

---

## 11. Expected Output

Your output will vary.

Example:

```text
Starting EdgeFlux publisher layer demo

Processor Metrics
Hot-path processor latency | min: 0.700 µs | avg: 3.200 µs | p50: 2.100 µs | p95: 8.700 µs | p99: 15.900 µs | max: 200.000 µs
Processor end-to-end latency | min: 1.000 µs | avg: 10.500 µs | p50: 8.300 µs | p95: 25.200 µs | p99: 60.100 µs | max: 300.000 µs
DB writes handled: 5000
REST alerts handled: 250
Live updates handled: 5000
Publisher layer demo finished
```

Your exact numbers will be different.

---

## 12. Important Observation

The DB writer has simulated delay:

```rust
tokio::time::sleep(Duration::from_millis(2)).await;
```

The REST worker has simulated delay:

```rust
tokio::time::sleep(Duration::from_millis(5)).await;
```

But those delays are not directly inside the processor.

The processor only sends work into queues.

That is the key architectural idea.

---

## 13. Is `send().await` Still a Possible Delay?

Yes.

This line can still wait:

```rust
db_sender.send(db_request).await
```

If the DB queue is full, processor waits.

That means output queues can still create backpressure.

This is not wrong.

It is a design decision.

A bounded queue protects memory.

But if output workers are too slow, backpressure eventually reaches the processor.

That is better than infinite memory growth.

---

## 14. What If We Do Not Want Processor to Wait?

In some systems, for non-critical outputs, we may use:

```rust
try_send()
```

Instead of:

```rust
send().await
```

`try_send()` does not wait.

If the queue is full, it returns an error immediately.

Then we can decide:

```text
drop low-priority event
increment dropped counter
send only latest value
sample events
raise overload alert
```

This is a common low-latency trade-off.

Important:

```text
Critical data should not be dropped silently.
Non-critical live dashboard updates may be droppable.
```

---

## 15. Output Priority

Not all outputs have same importance.

### Database persistence

Usually important:

```text
historical record
audit
analytics
traceability
```

Can be batched.

Should usually not be silently dropped.

### REST alert call

Important when alert is critical.

Needs:

```text
timeout
retry limit
failure queue
circuit breaker
```

### Live dashboard update

Usually less critical.

Can often tolerate:

```text
sampling
dropping old updates
sending latest value only
```

---

## 16. Why DB Writer Uses Batching

The DB worker stores requests in a batch:

```rust
let mut batch = Vec::with_capacity(100);
```

Then writes when batch reaches 100:

```rust
if batch.len() >= 100 {
    simulate_db_batch_write(&batch).await;
}
```

Batching is important because:

```text
one insert per event can be expensive
batch insert reduces overhead
database throughput improves
network/database roundtrips reduce
```

In real PostgreSQL, batching can make a huge difference.

---

## 17. Why REST Is Separate

REST calls are usually unpredictable.

They may suffer from:

```text
network delay
DNS delay
TLS overhead
server slowness
timeouts
rate limits
retries
```

So REST should not block the hot path directly.

The processor should create a request and hand it off.

---

## 18. Why Live Publisher Is Separate

Live outputs may include:

```text
WebSocket dashboard
MQTT topic
browser UI
mobile view
```

Clients may disconnect or slow down.

If one dashboard client is slow, it should not slow down telemetry ingestion.

Therefore live publishing should be isolated.

---

## 19. Current Architecture

This step creates:

```text
Producer
        ↓
Input channel
        ↓
Processor
        ↓
Output queues
        ├── DB writer
        ├── REST worker
        └── Live publisher
```

This is a realistic production pattern.

---

## 20. Low-Latency Design Lesson

Low latency is not only about making code fast.

It is about isolating slow dependencies.

Important question:

```text
Can this operation block or wait unpredictably?
```

If yes, keep it out of the hot path.

Examples:

```text
database call
HTTP call
file write
cloud publish
terminal logging
slow client broadcast
```

---

## 21. Common Beginner Mistakes

### Mistake 1

```text
Putting database insert directly in event processor.
```

This makes database latency part of event latency.

### Mistake 2

```text
Calling REST API directly on every event.
```

This makes external network latency part of the hot path.

### Mistake 3

```text
Using unbounded output queues.
```

This can hide overload and consume memory.

### Mistake 4

```text
Treating all outputs as equally important.
```

DB, alerts, and live dashboards need different policies.

### Mistake 5

```text
Not measuring output queue depth.
```

Queue depth shows whether output workers are falling behind.

---

## 22. What This Code Does Not Yet Include

This step does not yet include:

```text
real database driver
real HTTP client
real MQTT broker
real WebSocket server
retry logic
timeout logic
dead-letter queue
queue depth metrics
drop policy
graceful shutdown
```

That is okay.

This step teaches placement and architecture.

---

## 23. Production Improvement Ideas

Later, we can add:

```text
DB batch insert using SQLx
REST client using reqwest
MQTT publish using rumqttc
WebSocket using tokio-tungstenite or Axum
timeout using tokio::time::timeout
retry with exponential backoff
dead-letter queue for failed outputs
metrics for queue length and dropped messages
```

But we will add these carefully.

---

## 24. Mini Practice Tasks

### Task 1

Change:

```rust
const REST_CHANNEL_CAPACITY: usize = 10;
```

Run again.

Observe whether processor latency changes.

---

### Task 2

Increase REST delay:

```rust
tokio::time::sleep(Duration::from_millis(50)).await;
```

Observe what happens.

---

### Task 3

Change REST sending to `try_send()` for alerts.

Count dropped alerts.

Think carefully:

```text
Is dropping alerts acceptable?
```

Usually no.

---

### Task 4

Change live publisher to use `try_send()`.

Count dropped live updates.

Think carefully:

```text
Is dropping live dashboard updates acceptable?
```

Often yes, if latest value is sent later.

---

### Task 5

Add a counter for database batches written.

Print:

```text
DB batches handled
DB events handled
```

---

## 25. LinkedIn Learning Note

Later, you can convert this into a LinkedIn post:

```text
In EdgeFlux-Lite, I added a publisher layer after the real-time processor.

Key design:
The processor should not directly wait on database writes, REST calls, or live dashboard publishing.

Instead, it hands off work to separate bounded queues:
- DB writer worker
- REST alert worker
- live publisher worker

This keeps the hot path predictable and makes output backpressure visible.
```

---

## 26. Key Takeaways

- Database and REST calls should not directly block the hot path.
- Use separate bounded queues for output workers.
- Bounded queues make overload visible.
- DB writes should often be batched.
- REST calls need timeout, retry, and failure handling later.
- Live dashboard updates may be droppable or sampled.
- `send().await` can still apply backpressure.
- `try_send()` can avoid waiting but may drop data.
- Different outputs need different reliability policies.
- Low-latency architecture isolates slow dependencies.

---

## 27. What Comes Next

In Step 18, we will learn:

```text
Add metrics dashboard foundation
```

We will expose basic pipeline metrics so we can observe event count, queue behavior, and p50/p95/p99 values.
