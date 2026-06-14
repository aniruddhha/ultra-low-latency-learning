# Step 16: Add a Modbus TCP Simulator

## 1. Learning Goal

By the end of this step, you should understand how to safely simulate industrial PLC-style data using a Modbus TCP-like approach.

We will not connect to real PLCs yet.

We will not reverse-engineer any vendor protocol.

Instead, we will simulate the idea of reading industrial registers and converting them into internal EdgeFlux events.

This helps us move EdgeFlux-Lite from a generic event pipeline toward an industrial telemetry gateway.

---

## 2. Why Modbus TCP?

Modbus TCP is a widely used industrial communication style.

It is simpler than many vendor-specific PLC protocols.

For learning and portfolio development, it is a good starting point because:

```text
it is easy to understand
it is register-based
it maps well to machine telemetry
it avoids vendor reverse-engineering
it is common in industrial environments
```

In real systems, you may read values like:

```text
holding register 40001 = temperature
holding register 40002 = rpm
coil 00001 = machine running
input register 30001 = vibration
```

For now, we will simulate these values.

---

## 3. Important Safety and Legal Note

Do not reverse-engineer proprietary PLC protocols.

Do not connect experimental software directly to production machines.

Correct professional approach:

```text
Use open protocols.
Use simulators first.
Use test PLCs or lab devices.
Use read-only access first.
Get plant approval before connecting.
Follow OT/security rules.
```

For EdgeFlux-Lite, we will start with a simulator.

---

## 4. Simple Explanation

A PLC often exposes machine values through registers.

Example:

```text
Register 1 = temperature
Register 2 = rpm
Register 3 = vibration
Register 4 = status
```

The gateway reads these registers periodically.

Then it converts raw register values into meaningful events.

Example:

```text
temperature_raw = 725
scale = 0.1
temperature = 72.5
```

So the pipeline becomes:

```text
Register simulator
        ↓
Modbus-like reader
        ↓
Tag decoder
        ↓
Internal event pipeline
        ↓
Metrics
```

---

## 5. What Is a Register?

A register is a small storage location in an industrial device.

For our learning:

```text
register address 1 stores temperature
register address 2 stores rpm
register address 3 stores vibration
register address 4 stores machine status
```

A register usually stores a number.

The meaning of the number comes from configuration.

Example:

```text
Register 1 value = 725
Configured scale = 0.1
Engineering value = 72.5 °C
```

---

## 6. What Is a Tag?

A tag is a named signal.

Example:

```text
temperature
rpm
vibration
machine_status
```

A tag maps a human-readable meaning to a register.

Example tag config:

```text
tag_id: 1
name: temperature
register: 1
scale: 0.1
unit: Celsius
```

In low-latency hot path, we usually avoid strings and use numeric IDs:

```text
tag_id 1 = temperature
tag_id 2 = rpm
tag_id 3 = vibration
tag_id 4 = status
```

The human-readable names can stay in configuration or UI.

---

## 7. What We Will Build

We will build a Rust program with:

```text
1. Simulated Modbus register block
2. Polling loop
3. Register-to-event decoder
4. Bounded channel
5. Processor
6. Queue wait and end-to-end metrics
```

This is a simulation.

But conceptually, it behaves like:

```text
Read industrial values
        ↓
Convert to telemetry events
        ↓
Send through internal pipeline
```

---

## 8. Project Setup

Create a new Rust project:

```bash
cargo new edgeflux_modbus_simulator
cd edgeflux_modbus_simulator
```

Open `Cargo.toml` and add Tokio:

```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

Replace `src/main.rs` with the code below.

---

## 9. Rust Code: Modbus-Style Simulator + Pipeline

```rust
use std::time::{Duration, Instant};
use tokio::sync::mpsc;

const POLL_COUNT: u64 = 1_000;
const CHANNEL_CAPACITY: usize = 1_000;

const MACHINE_ID_PRESS_01: u32 = 101;

const TAG_TEMPERATURE: u32 = 1;
const TAG_RPM: u32 = 2;
const TAG_VIBRATION: u32 = 3;
const TAG_STATUS: u32 = 4;

#[derive(Debug)]
struct TelemetryEvent {
    event_id: u64,
    machine_id: u32,
    tag_id: u32,
    value: f64,
    created_at: Instant,
    queued_at: Instant,
}

struct Metrics {
    queue_wait_nanos: Vec<u128>,
    end_to_end_nanos: Vec<u128>,
}

#[tokio::main]
async fn main() {
    println!("Starting EdgeFlux Modbus TCP simulator");

    let (sender, receiver) = mpsc::channel::<TelemetryEvent>(CHANNEL_CAPACITY);

    let producer_handle = tokio::spawn(async move {
        run_modbus_simulator(sender).await;
    });

    let consumer_handle = tokio::spawn(async move {
        run_processor(receiver).await
    });

    producer_handle.await.expect("simulator task failed");

    let mut metrics = consumer_handle.await.expect("processor task failed");

    print_metrics(&mut metrics);

    println!("Modbus simulator pipeline finished");
}

async fn run_modbus_simulator(sender: mpsc::Sender<TelemetryEvent>) {
    let mut event_id = 0_u64;

    for poll_index in 1..=POLL_COUNT {
        let registers = read_simulated_registers(poll_index);

        let events = decode_registers_to_events(&registers, &mut event_id);

        for mut event in events {
            event.queued_at = Instant::now();
            sender.send(event).await.expect("failed to send telemetry event");
        }

        tokio::time::sleep(Duration::from_millis(1)).await;
    }
}

fn read_simulated_registers(poll_index: u64) -> [u16; 4] {
    let temperature_raw = 700 + (poll_index % 100) as u16;
    let rpm_raw = 1400 + (poll_index % 200) as u16;
    let vibration_raw = 20 + (poll_index % 30) as u16;
    let status_raw = if poll_index % 250 == 0 { 2 } else { 1 };

    [temperature_raw, rpm_raw, vibration_raw, status_raw]
}

fn decode_registers_to_events(registers: &[u16; 4], event_id: &mut u64) -> Vec<TelemetryEvent> {
    let created_at = Instant::now();

    let temperature = registers[0] as f64 * 0.1;
    let rpm = registers[1] as f64;
    let vibration = registers[2] as f64 * 0.01;
    let status = registers[3] as f64;

    let mut events = Vec::with_capacity(4);

    *event_id += 1;
    events.push(TelemetryEvent {
        event_id: *event_id,
        machine_id: MACHINE_ID_PRESS_01,
        tag_id: TAG_TEMPERATURE,
        value: temperature,
        created_at,
        queued_at: created_at,
    });

    *event_id += 1;
    events.push(TelemetryEvent {
        event_id: *event_id,
        machine_id: MACHINE_ID_PRESS_01,
        tag_id: TAG_RPM,
        value: rpm,
        created_at,
        queued_at: created_at,
    });

    *event_id += 1;
    events.push(TelemetryEvent {
        event_id: *event_id,
        machine_id: MACHINE_ID_PRESS_01,
        tag_id: TAG_VIBRATION,
        value: vibration,
        created_at,
        queued_at: created_at,
    });

    *event_id += 1;
    events.push(TelemetryEvent {
        event_id: *event_id,
        machine_id: MACHINE_ID_PRESS_01,
        tag_id: TAG_STATUS,
        value: status,
        created_at,
        queued_at: created_at,
    });

    events
}

async fn run_processor(mut receiver: mpsc::Receiver<TelemetryEvent>) -> Metrics {
    let mut metrics = Metrics {
        queue_wait_nanos: Vec::new(),
        end_to_end_nanos: Vec::new(),
    };

    let mut hot_count = 0_u64;
    let mut fault_count = 0_u64;

    while let Some(event) = receiver.recv().await {
        let dequeued_at = Instant::now();

        let queue_wait = dequeued_at.duration_since(event.queued_at);

        process_event(&event, &mut hot_count, &mut fault_count);

        let processed_at = Instant::now();

        let end_to_end = processed_at.duration_since(event.created_at);

        metrics.queue_wait_nanos.push(queue_wait.as_nanos());
        metrics.end_to_end_nanos.push(end_to_end.as_nanos());
    }

    println!("Hot temperature events detected: {}", hot_count);
    println!("Fault status events detected: {}", fault_count);

    metrics
}

fn process_event(event: &TelemetryEvent, hot_count: &mut u64, fault_count: &mut u64) {
    if event.tag_id == TAG_TEMPERATURE && event.value > 75.0 {
        *hot_count += 1;
    }

    if event.tag_id == TAG_STATUS && event.value == 2.0 {
        *fault_count += 1;
    }

    let _event_identity = event.event_id + event.machine_id as u64 + event.tag_id as u64;
}

fn print_metrics(metrics: &mut Metrics) {
    println!();
    println!("Telemetry Pipeline Metrics");
    println!("Events processed: {}", metrics.end_to_end_nanos.len());

    print_latency_group("Queue wait", &mut metrics.queue_wait_nanos);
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

## 10. How to Run

Run first in debug mode:

```bash
cargo run
```

Then run in release mode:

```bash
cargo run --release
```

Release mode gives more realistic performance numbers.

---

## 11. Expected Output

Your output will vary.

Example:

```text
Starting EdgeFlux Modbus TCP simulator
Hot temperature events detected: 249
Fault status events detected: 4

Telemetry Pipeline Metrics
Events processed: 4000
Queue wait latency | min: 0.125 µs | avg: 12.500 µs | p50: 8.100 µs | p95: 40.200 µs | p99: 90.500 µs | max: 300.000 µs
End-to-end latency | min: 0.300 µs | avg: 18.000 µs | p50: 12.700 µs | p95: 55.100 µs | p99: 120.200 µs | max: 450.000 µs
Modbus simulator pipeline finished
```

Your exact numbers will be different.

That is normal.

---

## 12. What This Code Teaches

This code teaches how industrial-style data enters the pipeline.

Conceptually:

```text
read registers
        ↓
decode register values
        ↓
create telemetry events
        ↓
send through bounded channel
        ↓
process events
        ↓
measure latency
```

This is the basic shape of an industrial telemetry gateway.

---

## 13. Important: This Is Not a Real Modbus Client Yet

This step simulates Modbus-like data.

It does not implement the full Modbus TCP protocol.

A real Modbus TCP client would need to:

```text
connect to device on TCP port 502
send Modbus request frame
receive Modbus response frame
decode function codes
handle transaction IDs
handle unit IDs
handle errors
handle timeouts
handle reconnects
```

We are not doing that yet.

This step is about understanding how register data becomes telemetry events.

---

## 14. Why We Generate 4 Events Per Poll

Each poll reads 4 registers:

```text
temperature
rpm
vibration
status
```

Each register becomes one telemetry event.

So:

```text
1000 polls × 4 tags = 4000 events
```

This is why output says around:

```text
Events processed: 4000
```

---

## 15. Why We Use Numeric IDs

We use:

```rust
machine_id: u32
tag_id: u32
```

instead of strings.

Reason:

```text
numeric IDs are compact
numeric IDs avoid string allocation
numeric IDs compare quickly
numeric IDs are better for hot path
```

Human-readable names belong in configuration, UI, logs, or metadata.

Hot path can use numeric IDs.

---

## 16. Register Scaling

Raw register values often need scaling.

Example:

```text
temperature_raw = 725
scale = 0.1
temperature = 72.5
```

In code:

```rust
let temperature = registers[0] as f64 * 0.1;
```

This converts raw register data into engineering value.

This is common in industrial systems.

---

## 17. Status Codes

Instead of sending text:

```text
running
fault
stopped
```

industrial systems often use numeric status codes.

Example:

```text
0 = stopped
1 = running
2 = fault
```

In code:

```rust
let status_raw = if poll_index % 250 == 0 { 2 } else { 1 };
```

This simulates occasional machine fault status.

---

## 18. Low-Latency View

This simulation is still not fully optimized.

It uses:

```text
Vec allocation per poll
Tokio mpsc channel
f64 values
metrics vectors
```

That is okay for learning.

Future optimizations may include:

```text
fixed-size arrays
preallocated buffers
ring buffer
binary event format
batching metrics
separate metrics aggregation
```

But we should not optimize blindly.

We measure first.

---

## 19. Where Database and REST API Calls Should Go

Database and REST API calls should not be inside this hot path:

```text
read registers
decode
send event
process
```

Instead:

```text
Processor
   ├── fast alert decision
   ├── send to DB writer queue
   ├── send to REST output queue
   └── send to WebSocket/MQTT publisher queue
```

Correct architecture:

```text
Telemetry Processor
        ↓
Separate bounded queues
        ├── DB Writer Task
        ├── REST Caller Task
        ├── MQTT Publisher Task
        └── WebSocket Publisher Task
```

This keeps the core pipeline predictable.

---

## 20. Common Beginner Mistakes

### Mistake 1

```text
Connecting to real PLCs too early.
```

Use simulator first.

### Mistake 2

```text
Putting string names in every hot-path event.
```

Use numeric IDs in the hot path.

### Mistake 3

```text
Writing every event to database directly inside processor.
```

Use separate DB writer queue.

### Mistake 4

```text
Assuming polling interval is same as latency.
```

Polling interval and processing latency are different.

### Mistake 5

```text
Ignoring scaling and tag mapping.
```

Raw registers need meaning.

---

## 21. Mini Practice Tasks

### Task 1

Change poll count:

```rust
const POLL_COUNT: u64 = 10_000;
```

Run in release mode.

Observe event count and p99.

### Task 2

Change polling interval:

```rust
tokio::time::sleep(Duration::from_micros(500)).await;
```

Observe metrics.

### Task 3

Add one more tag:

```text
pressure
```

Add:

```text
TAG_PRESSURE
registers[4]
decode logic
event creation
```

You will need to change array size from `[u16; 4]` to `[u16; 5]`.

### Task 4

Add an alarm rule:

```text
vibration > 0.45
```

Count vibration alarm events.

---

## 22. LinkedIn Learning Note

Later, you can convert this into a LinkedIn post:

```text
In EdgeFlux-Lite, I added a Modbus TCP-style simulator.

The goal is not to reverse-engineer vendor PLC protocols.

The simulator models industrial register polling:
- raw register values
- scaling into engineering values
- numeric machine IDs
- numeric tag IDs
- bounded internal pipeline
- p50/p95/p99 latency metrics

This creates a safe foundation before connecting real industrial protocols.
```

---

## 23. Key Takeaways

- Modbus-style systems expose values through registers.
- Registers need tag mapping and scaling.
- Simulators are safer than real PLC connections during learning.
- Numeric IDs are better than strings in hot paths.
- One poll can generate multiple telemetry events.
- Database and REST calls should be separate from the hot path.
- Bounded channels keep overload visible.
- Stage-wise latency metrics remain important.
- This step moves EdgeFlux-Lite closer to industrial telemetry.

---

## 24. What Comes Next

In Step 17, we will learn:

```text
Add publisher layer
```

We will add separate output workers for publishing data without blocking the hot path.
