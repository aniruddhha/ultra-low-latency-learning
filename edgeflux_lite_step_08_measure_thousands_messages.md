# Step 8: Measure Thousands of Messages

## 1. Learning Goal

By the end of this step, you should understand how to measure latency for many messages instead of only one message.

In Step 7, we measured latency for one TCP message.

In this step, we will send thousands of timestamped events and calculate:

```text
minimum latency
maximum latency
average latency
p50 latency
p95 latency
p99 latency
throughput
```

This is an important step toward making **EdgeFlux-Lite** look like a serious ultra-low-latency system project.

---

## 2. Why One Message Is Not Enough

Measuring one message is useful for learning.

But one message does not prove system performance.

Example:

```text
Run 1 latency: 80 µs
```

This only tells us what happened once.

The next message may take:

```text
100 µs
500 µs
2 ms
10 ms
```

Low-latency systems care about repeated behavior.

So we need to measure many events.

---

## 3. Simple Explanation

The idea is:

```text
Client sends many timestamped events
        ↓
Server receives each event
        ↓
Server calculates latency for each event
        ↓
Server stores latency values
        ↓
Server calculates statistics
```

This gives us a better picture of performance.

---

## 4. Real-World Analogy

Imagine testing a toll booth.

If you measure only one car, you cannot say the toll booth is fast.

You need to measure many cars:

```text
Car 1 took 5 seconds
Car 2 took 6 seconds
Car 3 took 5 seconds
Car 4 took 20 seconds
Car 5 took 5 seconds
...
```

Then you can calculate:

```text
normal waiting time
slowest waiting time
p95 waiting time
p99 waiting time
cars per hour
```

That is what we are doing with software events.

---

## 5. What We Will Build

We will build:

```text
1. A TCP server that receives many events.
2. A generator that sends many timestamped events.
3. The server stores latency values.
4. The server prints latency statistics after receiving all events.
```

For learning, we will send:

```text
10,000 events
```

You can increase this later.

---

## 6. Important Design Choice

We will still use newline-based text messages.

This is not the final low-latency format.

But it keeps the concept easy.

Later, we will move to:

```text
binary event format
length-prefixed framing
zero-copy parsing
lock-free pipeline
```

For now, the goal is measurement.

---

## 7. Project Setup

Create a new Rust project:

```bash
cargo new edgeflux_many_message_latency
cd edgeflux_many_message_latency
```

Create this structure:

```text
edgeflux_many_message_latency/
    Cargo.toml
    src/
        bin/
            server.rs
            generator.rs
```

---

## 8. Server Code

Create this file:

```text
src/bin/server.rs
```

Add this code:

```rust
// Bring TcpListener into the program so we can create a TCP server.
use std::net::TcpListener;

// Bring BufRead and BufReader into the program so we can read incoming data line by line.
use std::io::{BufRead, BufReader};

// Bring SystemTime and UNIX_EPOCH into the program so we can capture current timestamp.
use std::time::{SystemTime, UNIX_EPOCH};

// Define how many events the server expects to receive.
const EXPECTED_EVENTS: usize = 10_000;

// Start the server program.
fn main() {
    // Create a TCP server that listens on local machine port 9000.
    let listener = TcpListener::bind("127.0.0.1:9000")
        .expect("Failed to bind server to 127.0.0.1:9000");

    // Print startup information.
    println!("EdgeFlux latency statistics server listening on 127.0.0.1:9000");

    // Wait for incoming client connections.
    for stream_result in listener.incoming() {
        // Convert the incoming connection result into a TCP stream.
        let stream = stream_result.expect("Failed to accept client connection");

        // Print a message when the generator connects.
        println!("Event generator connected");

        // Wrap the TCP stream in BufReader so we can read events line by line.
        let reader = BufReader::new(stream);

        // Create a vector to store latency values in nanoseconds.
        let mut latencies_nanos: Vec<u128> = Vec::with_capacity(EXPECTED_EVENTS);

        // Capture the time when the server starts receiving events.
        let receive_start_nanos = current_time_nanos();

        // Read incoming event lines.
        for line_result in reader.lines() {
            // Convert the received line into a string.
            let line = line_result.expect("Failed to read event line");

            // Capture current server timestamp after receiving the line.
            let received_at_nanos = current_time_nanos();

            // Extract the send timestamp from the event.
            let sent_at_nanos = extract_sent_at_nanos(&line);

            // Calculate message latency.
            let latency_nanos = received_at_nanos - sent_at_nanos;

            // Store latency for later statistics.
            latencies_nanos.push(latency_nanos);

            // Stop after the expected number of events.
            if latencies_nanos.len() == EXPECTED_EVENTS {
                break;
            }
        }

        // Capture the time when the server finished receiving events.
        let receive_end_nanos = current_time_nanos();

        // Print latency statistics.
        print_latency_statistics(&mut latencies_nanos, receive_start_nanos, receive_end_nanos);

        // Stop the server after one benchmark run.
        break;
    }
}

// Define a function that returns current system time in nanoseconds.
fn current_time_nanos() -> u128 {
    // Get duration since UNIX epoch.
    let duration = SystemTime::now()
        .duration_since(UNIX_EPOCH)
        .expect("System time is before UNIX epoch");

    // Return total nanoseconds.
    duration.as_nanos()
}

// Define a function that extracts sent_at_nanos from an event line.
fn extract_sent_at_nanos(event: &str) -> u128 {
    // Split the event line into fields using semicolon.
    for field in event.split(';') {
        // Check if this field contains the send timestamp.
        if field.starts_with("sent_at_nanos=") {
            // Remove the field name and keep only the numeric value.
            let value = field.trim_start_matches("sent_at_nanos=");

            // Convert the numeric text into u128.
            return value
                .parse::<u128>()
                .expect("Failed to parse sent_at_nanos");
        }
    }

    // Stop if the event does not contain sent_at_nanos.
    panic!("sent_at_nanos field not found");
}

// Define a function that prints latency statistics.
fn print_latency_statistics(
    latencies_nanos: &mut Vec<u128>,
    receive_start_nanos: u128,
    receive_end_nanos: u128,
) {
    // Sort latency values from smallest to largest.
    latencies_nanos.sort();

    // Count how many events were measured.
    let count = latencies_nanos.len();

    // Calculate minimum latency.
    let min_latency = latencies_nanos[0];

    // Calculate maximum latency.
    let max_latency = latencies_nanos[count - 1];

    // Calculate total latency.
    let total_latency: u128 = latencies_nanos.iter().sum();

    // Calculate average latency.
    let average_latency = total_latency / count as u128;

    // Calculate p50 latency.
    let p50 = percentile(latencies_nanos, 50.0);

    // Calculate p95 latency.
    let p95 = percentile(latencies_nanos, 95.0);

    // Calculate p99 latency.
    let p99 = percentile(latencies_nanos, 99.0);

    // Calculate total receiving duration in seconds.
    let total_receive_seconds = (receive_end_nanos - receive_start_nanos) as f64 / 1_000_000_000.0;

    // Calculate throughput as events received per second.
    let throughput = count as f64 / total_receive_seconds;

    // Print a blank line for cleaner output.
    println!();

    // Print benchmark heading.
    println!("Latency Statistics");

    // Print total number of events.
    println!("Events received: {}", count);

    // Print throughput.
    println!("Throughput: {:.2} events/second", throughput);

    // Print minimum latency in microseconds.
    println!("Min latency: {:.3} µs", min_latency as f64 / 1000.0);

    // Print average latency in microseconds.
    println!("Average latency: {:.3} µs", average_latency as f64 / 1000.0);

    // Print p50 latency in microseconds.
    println!("p50 latency: {:.3} µs", p50 as f64 / 1000.0);

    // Print p95 latency in microseconds.
    println!("p95 latency: {:.3} µs", p95 as f64 / 1000.0);

    // Print p99 latency in microseconds.
    println!("p99 latency: {:.3} µs", p99 as f64 / 1000.0);

    // Print maximum latency in microseconds.
    println!("Max latency: {:.3} µs", max_latency as f64 / 1000.0);
}

// Define a function that calculates percentile from sorted values.
fn percentile(sorted_values: &[u128], percentile_value: f64) -> u128 {
    // Calculate index for requested percentile.
    let index = ((percentile_value / 100.0) * (sorted_values.len() as f64 - 1.0)).round() as usize;

    // Return the value at calculated index.
    sorted_values[index]
}
```

---

## 9. Generator Code

Create this file:

```text
src/bin/generator.rs
```

Add this code:

```rust
// Bring TcpStream into the program so the generator can connect to the server.
use std::net::TcpStream;

// Bring Write into the program so the generator can send bytes to the server.
use std::io::Write;

// Bring SystemTime and UNIX_EPOCH into the program so we can create send timestamps.
use std::time::{SystemTime, UNIX_EPOCH};

// Define how many events the generator should send.
const EVENT_COUNT: u64 = 10_000;

// Start the generator program.
fn main() {
    // Connect to the latency statistics server.
    let mut stream = TcpStream::connect("127.0.0.1:9000")
        .expect("Failed to connect to latency statistics server");

    // Print confirmation after connection.
    println!("Connected to EdgeFlux latency statistics server");

    // Send many events.
    for event_id in 1..=EVENT_COUNT {
        // Capture timestamp just before creating and sending the event.
        let sent_at_nanos = current_time_nanos();

        // Create a changing temperature value.
        let temperature = 70.0 + ((event_id % 100) as f64 * 0.1);

        // Create one timestamped machine event.
        let event = format!(
            "event_id={};sent_at_nanos={};machine_id=press_01;temperature={:.1};status=running\n",
            event_id,
            sent_at_nanos,
            temperature
        );

        // Send the event to the server.
        stream
            .write_all(event.as_bytes())
            .expect("Failed to send event to server");
    }

    // Flush the stream to push any buffered data.
    stream.flush().expect("Failed to flush TCP stream");

    // Print completion message.
    println!("Finished sending {} events", EVENT_COUNT);
}

// Define a function that returns current system time in nanoseconds.
fn current_time_nanos() -> u128 {
    // Get duration since UNIX epoch.
    let duration = SystemTime::now()
        .duration_since(UNIX_EPOCH)
        .expect("System time is before UNIX epoch");

    // Return total nanoseconds.
    duration.as_nanos()
}
```

---

## 10. How to Run

Open two terminals.

### Terminal 1: Run Server

```bash
cargo run --bin server
```

Expected output:

```text
EdgeFlux latency statistics server listening on 127.0.0.1:9000
```

Keep this running.

---

### Terminal 2: Run Generator

```bash
cargo run --bin generator
```

Expected generator output:

```text
Connected to EdgeFlux latency statistics server
Finished sending 10000 events
```

Expected server output:

```text
Event generator connected

Latency Statistics
Events received: 10000
Throughput: 120000.00 events/second
Min latency: 30.000 µs
Average latency: 500.000 µs
p50 latency: 420.000 µs
p95 latency: 900.000 µs
p99 latency: 1300.000 µs
Max latency: 3000.000 µs
```

Your numbers will be different.

That is normal.

---

## 11. What This Code Teaches

This step teaches the basic benchmark pattern:

```text
Send many events
Measure latency per event
Store latency values
Sort latency values
Calculate percentiles
Calculate throughput
Print summary
```

This is much better than measuring one event.

---

## 12. Why We Removed Sleep

In Step 6, the generator had sleep between events.

That helped us observe events slowly.

In this step, we removed sleep because we want to test higher event volume.

This sends events as fast as the simple generator can send them.

That helps us observe throughput and latency under more pressure.

---

## 13. Why We Do Not Print Every Event

Printing every event would slow the benchmark.

Bad benchmark style:

```text
Receive event
Print event
Receive event
Print event
```

Better benchmark style:

```text
Receive event
Measure latency
Store number
Print summary at the end
```

This is why the server prints only final statistics.

---

## 14. Important Limitation: Text Parsing

This benchmark still uses text messages like:

```text
event_id=1;sent_at_nanos=123;machine_id=press_01
```

Text parsing is easy to read but not ideal for low-latency systems.

Later, we will move toward binary messages.

Binary messages can reduce:

```text
message size
parsing cost
memory allocation
CPU overhead
```

But learning text first is the right approach.

---

## 15. Important Limitation: SystemTime

We are using `SystemTime` because the timestamp must travel from generator process to server process.

But for precise internal measurement inside one process, `Instant` is usually better.

Later, when measuring pipeline stages inside EdgeFlux-Lite, we will use better measurement patterns.

---

## 16. What Is Throughput Here?

Throughput is calculated as:

```text
events received / total receive time
```

Example:

```text
10,000 events / 0.1 seconds = 100,000 events/second
```

This tells us how many events per second the server received during the benchmark.

---

## 17. What Is p99 Here?

p99 means:

```text
99% of messages had latency at or below this value.
```

Example:

```text
p99 latency: 1300 µs
```

This means 99% of received events were measured at 1300 microseconds or less.

The slowest 1% were above that.

---

## 18. How This Builds Your Low-Latency Thinking

A beginner says:

```text
My TCP server is fast.
```

A stronger engineer says:

```text
My TCP server received 10,000 events and achieved 120,000 events/second.
```

A low-latency system designer says:

```text
My TCP ingestion benchmark processed 10,000 events with p50 latency of 420 µs and p99 latency of 1.3 ms.
```

That is the direction we want.

---

## 19. EdgeFlux-Lite Design Lesson

This step gives us the first benchmark-style output for EdgeFlux-Lite.

Current pipeline:

```text
Generator
        ↓
TCP text event
        ↓
Server receive
        ↓
Latency calculation
        ↓
Statistics
```

Future pipeline:

```text
Generator / Protocol Adapter
        ↓
Binary framed event
        ↓
Ingestion layer
        ↓
Zero-copy decoder
        ↓
Lock-free queue
        ↓
Processor
        ↓
Publisher
        ↓
Stage-wise latency statistics
```

We are building the measurement habit early.

---

## 20. Common Beginner Mistakes

### Mistake 1

```text
Benchmarking while printing every event.
```

This produces misleading results because terminal output is slow.

---

### Mistake 2

```text
Trusting one benchmark run.
```

Always run multiple times.

---

### Mistake 3

```text
Comparing numbers from debug builds.
```

Rust debug builds are slower.

For better benchmarking, use:

```bash
cargo run --release --bin server
cargo run --release --bin generator
```

But start with normal cargo run while learning.

---

### Mistake 4

```text
Thinking high throughput automatically means good p99 latency.
```

High throughput and good p99 are related but not the same.

---

## 21. Mini Practice Tasks

### Task 1

Run the benchmark 5 times.

Record:

```text
Run 1:
Throughput:
p50:
p95:
p99:
max:

Run 2:
Throughput:
p50:
p95:
p99:
max:
```

Observe whether p99 changes.

---

### Task 2

Change event count:

```rust
const EVENT_COUNT: u64 = 100_000;
const EXPECTED_EVENTS: usize = 100_000;
```

Run again.

Observe:

```text
Does throughput change?
Does p99 increase?
Does max latency increase?
```

---

### Task 3

Run in release mode:

Terminal 1:

```bash
cargo run --release --bin server
```

Terminal 2:

```bash
cargo run --release --bin generator
```

Compare with debug mode.

---

### Task 4

Add one more field to the event:

```text
vibration=0.04
```

Observe whether latency changes.

---

## 22. LinkedIn Learning Note

Later, you can convert this into a LinkedIn post:

```text
I added the first latency benchmark to EdgeFlux-Lite.

Instead of measuring one message, the system now sends thousands of timestamped events and reports:
- throughput
- min latency
- average latency
- p50 latency
- p95 latency
- p99 latency
- max latency

This is the beginning of measurable low-latency engineering.
```

---

## 23. Key Takeaways

- One message measurement is not enough.
- Serious latency testing needs many events.
- We store every event latency and calculate statistics.
- p50 shows normal behavior.
- p95 shows slower-end behavior.
- p99 shows tail latency.
- Throughput shows events processed per second.
- Printing every event can damage benchmark quality.
- Release mode gives more realistic performance than debug mode.
- EdgeFlux-Lite must be built around measurable latency statistics.

---

## 24. What Comes Next

In Step 9, we will learn:

```text
Understanding queues
```

Queues are a major concept in event-driven systems.

They help separate ingestion from processing, but they also introduce waiting time.

Understanding queues is essential for EdgeFlux-Lite.
