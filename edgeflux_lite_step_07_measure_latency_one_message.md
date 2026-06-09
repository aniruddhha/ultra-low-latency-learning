# Step 7: Measure Latency of One Message

## 1. Learning Goal

By the end of this step, you should understand how to measure the latency of one message travelling from a TCP client to a TCP server.

This is the first time we will measure a real message path.

In **EdgeFlux-Lite**, this idea will later become:

```text
Event created
        ↓
Event sent
        ↓
Event received
        ↓
Latency calculated
```

---

## 2. Simple Explanation

To measure message latency, we need two timestamps:

```text
send_time
receive_time
```

Then latency is:

```text
latency = receive_time - send_time
```

For example:

```text
Message sent at:     1000000 microseconds
Message received at: 1000500 microseconds

Latency = 500 microseconds
```

This means the message took 500 microseconds to reach the server.

---

## 3. Real-World Analogy

Imagine sending a courier parcel.

The sender writes:

```text
Dispatch time: 10:00 AM
```

The receiver notes:

```text
Received time: 10:30 AM
```

Delivery latency is:

```text
30 minutes
```

In software, we do the same thing, but with much smaller time units:

```text
milliseconds
microseconds
nanoseconds
```

---

## 4. Important Warning About Clocks

Measuring network latency accurately across two different machines is tricky.

Why?

Because the client machine clock and server machine clock may not be perfectly synchronized.

Example:

```text
Client clock: 10:00:00.000
Server clock: 09:59:59.900
```

If clocks are different, latency calculation may be wrong.

For this beginner step, we run client and server on the same machine:

```text
127.0.0.1
```

That means both programs use the same system clock.

This makes learning easier.

Later, we will learn better benchmarking techniques.

---

## 5. What We Will Build

We will build:

```text
1. A TCP server that reads one event.
2. A TCP client that sends one timestamped event.
3. The server calculates message latency.
```

Message example:

```text
event_id=1;sent_at_nanos=123456789000;machine_id=press_01;temperature=72.5
```

The server will extract `sent_at_nanos`.

Then it will compare it with current time.

---

## 6. Why Use Nanoseconds?

Nanoseconds are very small time units.

```text
1 second = 1,000,000,000 nanoseconds
1 millisecond = 1,000,000 nanoseconds
1 microsecond = 1,000 nanoseconds
```

We will store timestamps as nanoseconds because they are easy to subtract as integers.

But remember:

> Just because we store nanoseconds does not mean our measurement is perfectly nanosecond accurate.

The operating system, hardware, and measurement method affect accuracy.

---

## 7. Project Setup

Create a new Rust project:

```bash
cargo new edgeflux_single_message_latency
cd edgeflux_single_message_latency
```

Create this folder structure:

```text
edgeflux_single_message_latency/
    Cargo.toml
    src/
        bin/
            server.rs
            client.rs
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

// Bring SystemTime and UNIX_EPOCH into the program so we can get current timestamp.
use std::time::{SystemTime, UNIX_EPOCH};

// Start the server program.
fn main() {
    // Create a TCP server that listens on local machine port 9000.
    let listener = TcpListener::bind("127.0.0.1:9000")
        .expect("Failed to bind server to 127.0.0.1:9000");

    // Print a startup message so we know the server is running.
    println!("EdgeFlux latency server listening on 127.0.0.1:9000");

    // Wait for incoming client connections.
    for stream_result in listener.incoming() {
        // Convert the incoming connection result into a TCP stream.
        let stream = stream_result.expect("Failed to accept client connection");

        // Print a message when the client connects.
        println!("Client connected");

        // Wrap the TCP stream in BufReader so we can read complete lines.
        let reader = BufReader::new(stream);

        // Read incoming data line by line.
        for line_result in reader.lines() {
            // Convert the line result into an actual string.
            let line = line_result.expect("Failed to read event line");

            // Get the current server time in nanoseconds.
            let received_at_nanos = current_time_nanos();

            // Extract sent_at_nanos from the received event text.
            let sent_at_nanos = extract_sent_at_nanos(&line);

            // Calculate latency by subtracting send time from receive time.
            let latency_nanos = received_at_nanos - sent_at_nanos;

            // Print the full event received by the server.
            println!("Received event: {}", line);

            // Print the measured latency in nanoseconds.
            println!("Message latency: {} ns", latency_nanos);

            // Print the same latency in microseconds for easier understanding.
            println!("Message latency: {:.3} µs", latency_nanos as f64 / 1000.0);
        }

        // Print a message when the client disconnects.
        println!("Client disconnected");
    }
}

// Define a function that returns current system time in nanoseconds.
fn current_time_nanos() -> u128 {
    // Get duration since UNIX epoch.
    let duration = SystemTime::now()
        .duration_since(UNIX_EPOCH)
        .expect("System time is before UNIX epoch");

    // Convert seconds and nanoseconds into total nanoseconds.
    duration.as_nanos()
}

// Define a function that extracts sent_at_nanos from event text.
fn extract_sent_at_nanos(event: &str) -> u128 {
    // Split the event text using semicolon as the field separator.
    for field in event.split(';') {
        // Check whether the current field starts with sent_at_nanos.
        if field.starts_with("sent_at_nanos=") {
            // Remove the field name and keep only the numeric value.
            let value = field.trim_start_matches("sent_at_nanos=");

            // Convert the numeric text into u128.
            return value
                .parse::<u128>()
                .expect("Failed to parse sent_at_nanos");
        }
    }

    // Stop the program if sent_at_nanos is missing.
    panic!("sent_at_nanos field not found in event");
}
```

---

## 9. Client Code

Create this file:

```text
src/bin/client.rs
```

Add this code:

```rust
// Bring TcpStream into the program so the client can connect to the server.
use std::net::TcpStream;

// Bring Write into the program so the client can send bytes to the server.
use std::io::Write;

// Bring SystemTime and UNIX_EPOCH into the program so we can get current timestamp.
use std::time::{SystemTime, UNIX_EPOCH};

// Start the client program.
fn main() {
    // Connect to the server running on local machine port 9000.
    let mut stream = TcpStream::connect("127.0.0.1:9000")
        .expect("Failed to connect to latency server");

    // Capture the current time before sending the event.
    let sent_at_nanos = current_time_nanos();

    // Create one event that includes the send timestamp.
    let event = format!(
        "event_id=1;sent_at_nanos={};machine_id=press_01;temperature=72.5;status=running\n",
        sent_at_nanos
    );

    // Send the event bytes to the server.
    stream
        .write_all(event.as_bytes())
        .expect("Failed to send event to server");

    // Print the event sent by the client.
    print!("Sent event: {}", event);
}

// Define a function that returns current system time in nanoseconds.
fn current_time_nanos() -> u128 {
    // Get duration since UNIX epoch.
    let duration = SystemTime::now()
        .duration_since(UNIX_EPOCH)
        .expect("System time is before UNIX epoch");

    // Convert seconds and nanoseconds into total nanoseconds.
    duration.as_nanos()
}
```

---

## 10. How to Run

Open two terminal windows.

### Terminal 1: Run Server

```bash
cargo run --bin server
```

Expected output:

```text
EdgeFlux latency server listening on 127.0.0.1:9000
```

Keep the server running.

---

### Terminal 2: Run Client

```bash
cargo run --bin client
```

Expected client output:

```text
Sent event: event_id=1;sent_at_nanos=1760000000000000000;machine_id=press_01;temperature=72.5;status=running
```

Expected server output:

```text
Client connected
Received event: event_id=1;sent_at_nanos=1760000000000000000;machine_id=press_01;temperature=72.5;status=running
Message latency: 85000 ns
Message latency: 85.000 µs
Client disconnected
```

Your latency value will be different.

That is normal.

---

## 11. What This Code Teaches

This code teaches the first real latency measurement pattern:

```text
Client adds timestamp
        ↓
Client sends event
        ↓
Server receives event
        ↓
Server gets current timestamp
        ↓
Server subtracts send timestamp
        ↓
Server prints latency
```

This is the foundation of latency instrumentation.

---

## 12. Important Rust Concept: u128

We use `u128` for timestamp nanoseconds.

Why?

Because UNIX timestamp in nanoseconds is a very large number.

Example:

```text
1760000000000000000
```

This is too large for smaller integer types.

`u128` gives us a large unsigned integer range.

---

## 13. Important Rust Concept: String Parsing

The server receives this text:

```text
event_id=1;sent_at_nanos=123;machine_id=press_01
```

Then this function extracts the timestamp:

```rust
extract_sent_at_nanos(&line)
```

The function splits the string by semicolon:

```text
event_id=1
sent_at_nanos=123
machine_id=press_01
```

Then it finds the field that starts with:

```text
sent_at_nanos=
```

Then it converts the value into a number.

---

## 14. Why This Is Not Perfect Yet

This example is useful, but not perfect for serious benchmarking.

Limitations:

```text
It uses text parsing.
It uses SystemTime.
It measures client-to-server using wall-clock time.
It prints every message.
It sends only one event.
It does not calculate p50, p95, p99.
```

That is okay.

We are learning step by step.

---

## 15. SystemTime vs Instant

Rust has both:

```text
SystemTime
Instant
```

### SystemTime

`SystemTime` represents real clock time.

Example:

```text
Current date and time according to system clock.
```

It can be converted to UNIX timestamp.

But system time can change if the operating system adjusts the clock.

---

### Instant

`Instant` is better for measuring elapsed duration inside one process.

Example:

```text
Start timer
Do work
Stop timer
```

But `Instant` values are not easily transferred between separate processes.

That is why we used `SystemTime` in this beginner client-server example.

---

## 16. Low-Latency Design Lesson

This step introduces instrumentation.

Instrumentation means adding measurement points inside the system.

Without instrumentation, we only guess.

With instrumentation, we know:

```text
When event was created
When event was received
How long event took
Where delay may be happening
```

Low-latency engineering starts with measurement.

---

## 17. EdgeFlux-Lite Future Version

Later, an EdgeFlux-Lite event may carry multiple timestamps:

```text
created_at
received_at
decoded_at
queued_at
processed_at
published_at
```

Then we can calculate:

```text
network latency
decode latency
queue wait latency
processing latency
publish latency
end-to-end latency
```

This will make EdgeFlux-Lite look serious and measurable.

---

## 18. Common Beginner Mistakes

### Mistake 1

```text
Measuring only total runtime.
```

Total runtime is useful, but low-latency systems need event-level measurements.

---

### Mistake 2

```text
Using average latency only.
```

Later we need p50, p95, p99, and maximum latency.

---

### Mistake 3

```text
Printing every event during real benchmark.
```

Printing is fine for learning, but it can distort measurements.

---

### Mistake 4

```text
Trusting client-server timestamp measurement across different machines without clock sync.
```

For different machines, clocks must be synchronized, or measurement design must change.

---

## 19. Mini Practice Tasks

### Task 1

Run the client 5 times and write down latency values:

```text
Run 1:
Run 2:
Run 3:
Run 4:
Run 5:
```

Observe whether the latency is identical or different.

---

### Task 2

Add one more field to the event:

```text
vibration=0.04
```

Example:

```rust
let event = format!(
    "event_id=1;sent_at_nanos={};machine_id=press_01;temperature=72.5;vibration=0.04;status=running\n",
    sent_at_nanos
);
```

Run again.

Observe whether the server still extracts latency.

---

### Task 3

Add a sleep before sending the event:

```rust
std::thread::sleep(std::time::Duration::from_millis(10));
```

Important: Add it after timestamp creation but before sending.

Observe what happens to latency.

This teaches that if we timestamp too early, we include client-side waiting also.

---

## 20. LinkedIn Learning Note

Later, you can convert this into a post:

```text
In EdgeFlux-Lite, I added the first latency measurement.

The client attaches a timestamp to each event.
The server receives the event and calculates message latency.

This is the first step toward stage-wise latency tracking:
- created_at
- received_at
- decoded_at
- queued_at
- processed_at
- published_at

Low-latency engineering starts with measuring the event path.
```

---

## 21. Key Takeaways

- Message latency can be measured using send time and receive time.
- The formula is receive time minus send time.
- Running client and server on the same machine avoids clock synchronization issues for now.
- `SystemTime` gives wall-clock time.
- `Instant` is better for elapsed time inside one process.
- Text parsing is easy but not ideal for final low-latency design.
- Instrumentation is the foundation of serious low-latency engineering.
- EdgeFlux-Lite will eventually measure latency at every pipeline stage.

---

## 22. What Comes Next

In Step 8, we will learn:

```text
Measure thousands of messages
```

Instead of measuring one event, we will send many events and calculate basic latency statistics.
