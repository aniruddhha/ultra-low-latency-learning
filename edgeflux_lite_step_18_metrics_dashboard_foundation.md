# Step 18: Add Metrics Dashboard Foundation

## 1. Learning Goal

By the end of this step, you should understand how to expose basic pipeline metrics from EdgeFlux-Lite.

In earlier steps, we printed metrics at the end of the program.

Now we move toward production-style observability:

```text
system keeps running
metrics are updated continuously
metrics can be viewed from outside
```

This step introduces a simple HTTP `/metrics` endpoint.

---

## 2. Why Metrics Matter

A low-latency system without metrics is blind.

You need to know:

```text
How many events are received?
How many events are processed?
How many alerts are detected?
How many events are dropped?
What is p50 latency?
What is p95 latency?
What is p99 latency?
Is queue depth growing?
Is the system falling behind?
```

Without metrics, you are guessing.

---

## 3. Metrics vs Logs

### Logs

Logs are event details.

Example:

```text
2026-06-14 10:00:01 machine 101 temperature high
```

Logs are useful for investigation.

But logging every event can slow the system.

### Metrics

Metrics are numbers.

Example:

```text
events_processed_total = 500000
alerts_total = 120
p99_latency_us = 850
```

Metrics are better for dashboards and alerts.

For low latency, prefer metrics over per-event printing.

---

## 4. What We Will Build

We will build a Rust program with:

```text
1. Simulated event producer
2. Processor task
3. Shared metrics object
4. HTTP endpoint /metrics
5. Plain-text metrics output
```

When the program runs, you can open:

```text
http://127.0.0.1:8080/metrics
```

and see current metrics.

---

## 5. Important Design Decision

Metrics collection must not destroy hot-path performance.

Bad design:

```text
for every event:
    lock big metrics object
    sort latency vector
    print output
```

Better design:

```text
hot path updates simple counters
latency samples are stored carefully
dashboard reads summary periodically
```

In this learning step, we will keep it simple but still discuss production limits.

---

## 6. Project Setup

Create a new Rust project:

```bash
cargo new edgeflux_metrics_foundation
cd edgeflux_metrics_foundation
```

Open `Cargo.toml` and add dependencies:

```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
axum = "0.7"
```

`tokio` runs async tasks.

`axum` creates a simple HTTP endpoint.

---

## 7. Rust Code: Metrics Endpoint

Replace `src/main.rs` with this code:

```rust
use axum::extract::State;
use axum::routing::get;
use axum::Router;
use std::net::SocketAddr;
use std::sync::atomic::{AtomicU64, Ordering};
use std::sync::{Arc, Mutex};
use std::time::Instant;
use tokio::sync::mpsc;

const EVENT_COUNT: u64 = 50_000;
const CHANNEL_CAPACITY: usize = 1_000;

#[derive(Clone)]
struct AppState {
    metrics: Arc<Metrics>,
}

struct Metrics {
    events_received_total: AtomicU64,
    events_processed_total: AtomicU64,
    alerts_total: AtomicU64,
    dropped_total: AtomicU64,
    latency_samples_nanos: Mutex<Vec<u128>>,
}

#[derive(Debug)]
struct Event {
    id: u64,
    machine_id: u32,
    tag_id: u32,
    value: f64,
    created_at: Instant,
}

#[tokio::main]
async fn main() {
    let metrics = Arc::new(Metrics {
        events_received_total: AtomicU64::new(0),
        events_processed_total: AtomicU64::new(0),
        alerts_total: AtomicU64::new(0),
        dropped_total: AtomicU64::new(0),
        latency_samples_nanos: Mutex::new(Vec::with_capacity(EVENT_COUNT as usize)),
    });

    let state = AppState {
        metrics: Arc::clone(&metrics),
    };

    let (sender, receiver) = mpsc::channel::<Event>(CHANNEL_CAPACITY);

    let producer_metrics = Arc::clone(&metrics);
    let producer_handle = tokio::spawn(async move {
        run_producer(sender, producer_metrics).await;
    });

    let processor_metrics = Arc::clone(&metrics);
    let processor_handle = tokio::spawn(async move {
        run_processor(receiver, processor_metrics).await;
    });

    let http_handle = tokio::spawn(async move {
        run_http_server(state).await;
    });

    producer_handle.await.expect("producer failed");
    processor_handle.await.expect("processor failed");

    println!("Producer and processor finished.");
    println!("Metrics server is still running at http://127.0.0.1:8080/metrics");
    println!("Press Ctrl+C to stop.");

    http_handle.await.expect("http server failed");
}

async fn run_producer(sender: mpsc::Sender<Event>, metrics: Arc<Metrics>) {
    for id in 1..=EVENT_COUNT {
        let event = Event {
            id,
            machine_id: 101,
            tag_id: if id % 10 == 0 { 4 } else { 1 },
            value: 70.0 + ((id % 100) as f64 * 0.1),
            created_at: Instant::now(),
        };

        metrics.events_received_total.fetch_add(1, Ordering::Relaxed);

        if sender.send(event).await.is_err() {
            metrics.dropped_total.fetch_add(1, Ordering::Relaxed);
            break;
        }
    }
}

async fn run_processor(mut receiver: mpsc::Receiver<Event>, metrics: Arc<Metrics>) {
    while let Some(event) = receiver.recv().await {
        if is_alert(&event) {
            metrics.alerts_total.fetch_add(1, Ordering::Relaxed);
        }

        let processed_at = Instant::now();
        let latency_nanos = processed_at.duration_since(event.created_at).as_nanos();

        metrics.events_processed_total.fetch_add(1, Ordering::Relaxed);

        {
            let mut samples = metrics
                .latency_samples_nanos
                .lock()
                .expect("latency samples lock failed");

            samples.push(latency_nanos);
        }
    }
}

fn is_alert(event: &Event) -> bool {
    event.tag_id == 1 && event.value > 75.0
}

async fn run_http_server(state: AppState) {
    let app = Router::new()
        .route("/metrics", get(metrics_handler))
        .with_state(state);

    let addr = SocketAddr::from(([127, 0, 0, 1], 8080));

    println!("Metrics server running at http://127.0.0.1:8080/metrics");

    let listener = tokio::net::TcpListener::bind(addr)
        .await
        .expect("failed to bind metrics server");

    axum::serve(listener, app)
        .await
        .expect("metrics server failed");
}

async fn metrics_handler(State(state): State<AppState>) -> String {
    let received = state.metrics.events_received_total.load(Ordering::Relaxed);
    let processed = state.metrics.events_processed_total.load(Ordering::Relaxed);
    let alerts = state.metrics.alerts_total.load(Ordering::Relaxed);
    let dropped = state.metrics.dropped_total.load(Ordering::Relaxed);

    let mut samples_copy = {
        let samples = state
            .metrics
            .latency_samples_nanos
            .lock()
            .expect("latency samples lock failed");

        samples.clone()
    };

    let latency_summary = latency_summary_text(&mut samples_copy);

    format!(
        "edgeflux_events_received_total {}\nedgeflux_events_processed_total {}\nedgeflux_alerts_total {}\nedgeflux_dropped_total {}\n{}",
        received,
        processed,
        alerts,
        dropped,
        latency_summary
    )
}

fn latency_summary_text(values: &mut Vec<u128>) -> String {
    if values.is_empty() {
        return String::from(
            "edgeflux_latency_p50_us 0\nedgeflux_latency_p95_us 0\nedgeflux_latency_p99_us 0\nedgeflux_latency_max_us 0\n",
        );
    }

    values.sort();

    let p50 = percentile(values, 50.0) as f64 / 1000.0;
    let p95 = percentile(values, 95.0) as f64 / 1000.0;
    let p99 = percentile(values, 99.0) as f64 / 1000.0;
    let max = values[values.len() - 1] as f64 / 1000.0;

    format!(
        "edgeflux_latency_p50_us {:.3}\nedgeflux_latency_p95_us {:.3}\nedgeflux_latency_p99_us {:.3}\nedgeflux_latency_max_us {:.3}\n",
        p50, p95, p99, max
    )
}

fn percentile(sorted_values: &[u128], percentile_value: f64) -> u128 {
    let index = ((percentile_value / 100.0) * (sorted_values.len() as f64 - 1.0)).round() as usize;
    sorted_values[index]
}
```

---

## 8. How to Run

Run:

```bash
cargo run --release
```

Then open in browser:

```text
http://127.0.0.1:8080/metrics
```

You can also use curl:

```bash
curl http://127.0.0.1:8080/metrics
```

---

## 9. Expected Output

The `/metrics` page may show:

```text
edgeflux_events_received_total 50000
edgeflux_events_processed_total 50000
edgeflux_alerts_total 24500
edgeflux_dropped_total 0
edgeflux_latency_p50_us 75.200
edgeflux_latency_p95_us 210.400
edgeflux_latency_p99_us 520.700
edgeflux_latency_max_us 2000.100
```

Your exact values will be different.

That is normal.

---

## 10. Why Use Atomic Counters?

We use:

```rust
AtomicU64
```

for simple counters.

Example:

```rust
events_processed_total: AtomicU64
```

This allows multiple tasks to update counters safely without a Mutex.

For simple counters, atomics are efficient.

---

## 11. Why Use Mutex for Latency Samples?

Latency samples are stored in:

```rust
Mutex<Vec<u128>>
```

Why?

Because `Vec` is a complex data structure.

Multiple tasks cannot safely modify it without protection.

For learning, Mutex is okay.

But in a serious hot path, pushing every latency sample into a Mutex-protected vector may become expensive.

Later we may improve this with:

```text
sampling
histograms
per-worker buffers
lock-free metrics
HdrHistogram
Prometheus histogram
```

---

## 12. Important Performance Warning

This line inside the processor locks a Mutex:

```rust
let mut samples = metrics.latency_samples_nanos.lock().expect("latency samples lock failed");
```

This is okay for learning.

But for ultra-low-latency production, avoid locking a shared vector on every event.

Better approaches:

```text
record only sampled latencies
use per-worker local buffers
flush metrics periodically
use histogram library
use atomic counters for buckets
```

The goal of this step is architecture understanding, not final metrics optimization.

---

## 13. Why Clone Samples in Metrics Handler?

The HTTP handler does this:

```rust
samples.clone()
```

Then it sorts the copy.

Why?

Because sorting the original vector while the processor is running would block updates longer.

Better:

```text
lock briefly
copy current samples
unlock
sort copy outside lock
```

This is still not perfect, but it is better than sorting while holding the lock.

---

## 14. Why Plain Text Metrics?

Plain text is simple.

It looks like this:

```text
metric_name value
```

Example:

```text
edgeflux_events_processed_total 50000
```

This style is similar to Prometheus text metrics.

Later, a monitoring system can scrape metrics from this endpoint.

---

## 15. Dashboard Foundation vs Real Dashboard

This is not yet a visual dashboard.

It is a dashboard foundation.

Current:

```text
HTTP /metrics endpoint
plain text numbers
```

Future:

```text
Prometheus scrapes metrics
Grafana shows charts
alerts fire when p99 is high
queue depth is monitored
```

This is how many real production systems are observed.

---

## 16. Which Metrics Should EdgeFlux-Lite Expose?

Minimum useful metrics:

```text
events_received_total
events_processed_total
events_dropped_total
alerts_total
input_queue_depth
db_queue_depth
rest_queue_depth
live_queue_depth
processing_latency_p50
processing_latency_p95
processing_latency_p99
db_batches_total
rest_failures_total
publisher_failures_total
```

Queue depth is especially important.

If queue depth keeps increasing, the system is falling behind.

---

## 17. Queue Depth Metric

Tokio `mpsc::Sender` supports:

```rust
sender.capacity()
```

This tells remaining capacity, not direct queue length.

If you know total capacity:

```text
queue_depth = total_capacity - remaining_capacity
```

Queue depth helps answer:

```text
Is consumer keeping up?
Is output worker slow?
Is backpressure building?
```

---

## 18. Metrics and p99

p99 is useful, but calculating exact p99 by sorting all samples is expensive for long-running systems.

For learning, sorting is okay.

For production, use histograms.

Histogram idea:

```text
0-10 µs bucket
10-50 µs bucket
50-100 µs bucket
100-500 µs bucket
500-1000 µs bucket
```

Then approximate percentiles from buckets.

This avoids storing every latency value forever.

---

## 19. Common Beginner Mistakes

### Mistake 1

```text
Printing logs for every event instead of using metrics.
```

This slows the system and creates huge logs.

### Mistake 2

```text
Only counting events but not measuring latency.
```

Throughput without latency is incomplete.

### Mistake 3

```text
Only measuring average latency.
```

Average hides tail latency.

### Mistake 4

```text
Adding heavy metrics locks inside hot path.
```

Metrics should not become the bottleneck.

### Mistake 5

```text
Not exposing queue depth.
```

Queue depth shows overload early.

---

## 20. Production View

A production monitoring setup may look like:

```text
EdgeFlux-Lite
        ↓ exposes /metrics
Prometheus
        ↓ stores time-series metrics
Grafana
        ↓ visual dashboard
Alerts
        ↓ notify when p99 or queue depth is high
```

This is a common observability pattern.

---

## 21. EdgeFlux-Lite Architecture Progress

We now have:

```text
Telemetry producer
        ↓
Processor
        ↓
Metrics object
        ↓
HTTP /metrics endpoint
```

Later, this becomes:

```text
Protocol adapters
        ↓
Internal pipeline
        ↓
Publisher workers
        ↓
Metrics endpoint
        ↓
Grafana dashboard
```

---

## 22. Mini Practice Tasks

### Task 1

Run the program and open:

```text
http://127.0.0.1:8080/metrics
```

Refresh the page and observe values.

### Task 2

Add a new metric:

```text
edgeflux_hot_temperature_total
```

Increment it when temperature is high.

### Task 3

Add a new metric:

```text
edgeflux_status_fault_total
```

Create status events and count faults.

### Task 4

Add queue depth metric.

Hint:

```rust
sender.capacity()
```

You will need to think carefully about where the sender is available.

### Task 5

Replace the vector of all latency samples with a small histogram.

Start simple with buckets:

```text
0-10 µs
10-100 µs
100-1000 µs
1000+ µs
```

---

## 23. LinkedIn Learning Note

Later, you can convert this into a LinkedIn post:

```text
In EdgeFlux-Lite, I added a metrics endpoint.

The system now exposes:
- events received
- events processed
- alerts
- dropped events
- p50 latency
- p95 latency
- p99 latency
- max latency

Key learning:
Low-latency systems need observability.

Without metrics, p99 latency problems, queue buildup, and dropped events remain hidden.
```

---

## 24. Key Takeaways

- Metrics make the system observable.
- Logs are details; metrics are measurable signals.
- Do not print every event in a low-latency pipeline.
- Atomic counters are useful for simple metrics.
- Mutex-protected latency vectors are okay for learning, not final hot-path design.
- p99 calculation by sorting all samples is not scalable forever.
- Production systems often use histograms.
- `/metrics` endpoint is a foundation for Prometheus/Grafana.
- Queue depth is one of the most important overload signals.
- Metrics must not become the bottleneck.

---

## 25. What Comes Next

In Step 19, we will learn:

```text
Benchmark and optimize
```

We will understand how to run measurements carefully, compare changes, and avoid fake benchmark conclusions.
