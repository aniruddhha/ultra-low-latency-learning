# Step 6: Simple Event Generator

## 1. Learning Goal

By the end of this step, you should understand how to generate many machine-like events automatically and send them to a TCP server.

In Step 5, we manually sent one message from a TCP client to a TCP server.

In this step, we will improve the client so it behaves like a simple machine event generator.

This prepares us for **EdgeFlux-Lite**, where many events will continuously enter the system.

---

## 2. Simple Explanation

An event generator is a program that creates events repeatedly.

For EdgeFlux-Lite, an event may represent machine data.

Example event:

```text
machine_id=press_01;temperature=72.5;status=running
```

Instead of sending only one event, the generator sends many events:

```text
event 1
event 2
event 3
event 4
event 5
...
```

This helps us test how our server behaves when data keeps coming.

---

## 3. Real-World Analogy

Imagine a factory machine sending data every second.

Example:

```text
10:00:01 temperature=70
10:00:02 temperature=71
10:00:03 temperature=72
10:00:04 temperature=71
```

The machine does not send only one reading.

It keeps sending readings continuously.

Our event generator will simulate this behavior.

---

## 4. Why Event Generation Matters

Before building a real low-latency system, we need a way to create test data.

Without test events, we cannot measure:

```text
How many events the system can receive
How fast each event is processed
Whether the server can handle continuous input
Whether latency changes under load
Whether messages are lost or delayed
```

So the event generator becomes our testing tool.

---

## 5. How This Connects to EdgeFlux-Lite

The future EdgeFlux-Lite architecture will look like this:

```text
Machine / PLC / Sensor
        ↓
Protocol Adapter
        ↓
EdgeFlux-Lite Pipeline
        ↓
Publisher / Dashboard
```

But before connecting real PLCs, we will use:

```text
Event Generator
        ↓
TCP Server
        ↓
EdgeFlux-Lite Pipeline
```

This keeps learning simple and safe.

---

## 6. What We Will Build

We will build:

```text
1. A TCP server that continuously reads events.
2. A TCP event generator that sends multiple machine events.
```

The event generator will send messages like:

```text
event_id=1;machine_id=press_01;temperature=71.0;status=running
event_id=2;machine_id=press_01;temperature=72.0;status=running
event_id=3;machine_id=press_01;temperature=73.0;status=running
```

---

## 7. Important Problem From Step 5

In Step 5, the server used one `read()` call.

That was okay for one small message.

But now we will send many events.

So we need a simple way to separate events.

We will use newline-based framing.

Each event will end with:

```text
\n
```

Example:

```text
event_id=1;temperature=71.0\n
event_id=2;temperature=72.0\n
event_id=3;temperature=73.0\n
```

This means the server can read line by line.

---

## 8. What Is Newline-Based Framing?

Newline-based framing means:

> Every message ends when a newline character appears.

Example:

```text
message one\n
message two\n
message three\n
```

This is simple and beginner-friendly.

It is not the fastest framing method, but it helps us understand message boundaries.

Later, for low-latency binary protocols, we will learn length-prefixed framing and fixed-size framing.

---

## 9. Project Setup

Use the same project from Step 5 or create a new one:

```bash
cargo new edgeflux_event_generator
cd edgeflux_event_generator
```

Create this structure:

```text
edgeflux_event_generator/
    Cargo.toml
    src/
        bin/
            server.rs
            generator.rs
```

---

## 10. Server Code: Read Multiple Events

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

// Start the server program.
fn main() {
    // Create a TCP server that listens on local machine port 9000.
    let listener = TcpListener::bind("127.0.0.1:9000")
        .expect("Failed to bind TCP server to 127.0.0.1:9000");

    // Print a startup message so we know the server is running.
    println!("EdgeFlux event server listening on 127.0.0.1:9000");

    // Wait for incoming client connections.
    for stream_result in listener.incoming() {
        // Convert the incoming connection result into a TCP stream.
        let stream = stream_result.expect("Failed to accept client connection");

        // Print a message when the event generator connects.
        println!("Event generator connected");

        // Wrap the TCP stream in BufReader so we can read full lines.
        let reader = BufReader::new(stream);

        // Read incoming data line by line.
        for line_result in reader.lines() {
            // Convert the line result into a real string or stop if reading fails.
            let line = line_result.expect("Failed to read line from client");

            // Print the received event.
            println!("Received event: {}", line);
        }

        // Print a message when the client disconnects.
        println!("Event generator disconnected");
    }
}
```

---

## 11. Event Generator Code

Create this file:

```text
src/bin/generator.rs
```

Add this code:

```rust
// Bring TcpStream into the program so we can connect to the TCP server.
use std::net::TcpStream;

// Bring Write into the program so we can send bytes to the server.
use std::io::Write;

// Bring sleep into the program so we can pause between events.
use std::thread::sleep;

// Bring Duration into the program so we can define pause time.
use std::time::Duration;

// Define how many events the generator should send.
const EVENT_COUNT: u64 = 20;

// Start the event generator program.
fn main() {
    // Connect to the TCP server running on local machine port 9000.
    let mut stream = TcpStream::connect("127.0.0.1:9000")
        .expect("Failed to connect to EdgeFlux event server");

    // Print a message after successful connection.
    println!("Connected to EdgeFlux event server");

    // Generate and send multiple events.
    for event_id in 1..=EVENT_COUNT {
        // Create a simulated temperature value that changes with event id.
        let temperature = 70.0 + (event_id as f64 * 0.1);

        // Create one machine event as a text line.
        let event = format!(
            "event_id={};machine_id=press_01;temperature={:.1};status=running\n",
            event_id,
            temperature
        );

        // Send the event bytes to the server.
        stream
            .write_all(event.as_bytes())
            .expect("Failed to send event to server");

        // Print the event locally so we know what was sent.
        print!("Sent event: {}", event);

        // Pause for 200 milliseconds before sending the next event.
        sleep(Duration::from_millis(200));
    }

    // Print a final message after all events are sent.
    println!("Finished sending {} events", EVENT_COUNT);
}
```

---

## 12. How to Run

Open two terminal windows.

### Terminal 1: Run Server

```bash
cargo run --bin server
```

Expected output:

```text
EdgeFlux event server listening on 127.0.0.1:9000
```

Keep this running.

---

### Terminal 2: Run Event Generator

```bash
cargo run --bin generator
```

Expected generator output:

```text
Connected to EdgeFlux event server
Sent event: event_id=1;machine_id=press_01;temperature=70.1;status=running
Sent event: event_id=2;machine_id=press_01;temperature=70.2;status=running
...
Finished sending 20 events
```

Expected server output:

```text
Event generator connected
Received event: event_id=1;machine_id=press_01;temperature=70.1;status=running
Received event: event_id=2;machine_id=press_01;temperature=70.2;status=running
...
Event generator disconnected
```

---

## 13. Line-by-Line Explanation: Server

```rust
use std::net::TcpListener;
```

This imports `TcpListener`, which lets the server listen for TCP connections.

---

```rust
use std::io::{BufRead, BufReader};
```

This imports `BufReader` and `BufRead`.

`BufReader` adds buffering around the TCP stream.

`BufRead` gives us the ability to read incoming data line by line.

---

```rust
let listener = TcpListener::bind("127.0.0.1:9000")
```

This starts the server on local machine port 9000.

---

```rust
for stream_result in listener.incoming() {
```

This waits for clients to connect.

Each connection is handled one by one.

---

```rust
let reader = BufReader::new(stream);
```

This wraps the TCP stream in a buffered reader.

This makes line-by-line reading easier.

---

```rust
for line_result in reader.lines() {
```

This reads every incoming line from the client.

Each line is one event because our generator ends every event with `\n`.

---

```rust
let line = line_result.expect("Failed to read line from client");
```

This converts the line result into a real string.

If reading fails, the program stops with an error message.

---

```rust
println!("Received event: {}", line);
```

This prints the received event.

Later, instead of only printing, we will parse and process the event.

---

## 14. Line-by-Line Explanation: Generator

```rust
const EVENT_COUNT: u64 = 20;
```

This defines how many events the generator will send.

For learning, we start with 20 events.

Later, we can increase it to thousands or millions.

---

```rust
let mut stream = TcpStream::connect("127.0.0.1:9000")
```

This connects the generator to the TCP server.

---

```rust
for event_id in 1..=EVENT_COUNT {
```

This loop creates event IDs from 1 to 20.

Each loop creates and sends one event.

---

```rust
let temperature = 70.0 + (event_id as f64 * 0.1);
```

This creates a simulated temperature value.

The temperature changes slightly for each event.

---

```rust
let event = format!(...)
```

This creates a text event dynamically.

Example:

```text
event_id=1;machine_id=press_01;temperature=70.1;status=running
```

---

```rust
stream.write_all(event.as_bytes())
```

This sends the event over TCP as bytes.

---

```rust
sleep(Duration::from_millis(200));
```

This waits 200 milliseconds before sending the next event.

This simulates a machine sending periodic data.

---

## 15. Why We Added Sleep

The sleep makes event generation slow and easy to observe.

Without sleep, all events may be sent instantly.

For learning, slow generation is better.

Later, for benchmarking, we will reduce or remove sleep.

Example future modes:

```text
Slow mode: send 1 event every 200 ms
Fast mode: send events as fast as possible
Controlled mode: send 10,000 events/second
Burst mode: send many events suddenly
```

These modes help us test different system behaviors.

---

## 16. Is This Low Latency Yet?

Not yet.

This is still a learning step.

Important limitations:

```text
It uses text messages.
It uses newline framing.
It prints every event.
It sleeps between events.
It handles one connection at a time.
It does not measure latency yet.
```

But it teaches the foundation of event ingestion.

We are building step by step.

---

## 17. Why Printing Every Event Is Not Low-Latency Friendly

Printing to terminal is slow compared to memory operations.

In real low-latency systems, printing every event can destroy performance.

For now, printing helps us learn.

Later, we will replace excessive printing with metrics counters.

Bad for performance:

```text
Print every event
```

Better for performance:

```text
Count events
Measure latency
Print summary every second
```

---

## 18. EdgeFlux-Lite Design Lesson

Current version:

```text
Generator sends text events
        ↓
TCP server reads lines
        ↓
Server prints events
```

Future version:

```text
Generator sends timestamped events
        ↓
Server reads events
        ↓
Server measures receive latency
        ↓
Server parses event
        ↓
Server sends event to internal pipeline
```

This step gives us the input stream we need for future latency measurement.

---

## 19. Common Beginner Mistakes

### Mistake 1

```text
Thinking generated events are same as real machine data.
```

Generated events are only simulation.

They help us test and learn.

---

### Mistake 2

```text
Printing every event during benchmark.
```

Printing is useful for learning but bad for performance testing.

---

### Mistake 3

```text
Sending events without message boundaries.
```

We added newline framing so the server can separate events.

---

### Mistake 4

```text
Jumping to real PLC protocols too early.
```

First understand network input, events, framing, timing, and pipelines.

Protocols come later.

---

## 20. Mini Practice Tasks

### Task 1

Change event count:

```rust
const EVENT_COUNT: u64 = 50;
```

Run again.

Observe how the server behaves.

---

### Task 2

Change sleep time:

```rust
sleep(Duration::from_millis(50));
```

Run again.

Observe that events arrive faster.

---

### Task 3

Change machine ID:

```rust
machine_id=cnc_01
```

Run again.

Observe server output.

---

### Task 4

Add one more field:

```text
vibration=0.03
```

Example event:

```text
event_id=1;machine_id=press_01;temperature=70.1;vibration=0.03;status=running
```

This simulates richer machine telemetry.

---

## 21. LinkedIn Learning Note

Later, you can convert this into a LinkedIn post:

```text
In EdgeFlux-Lite, I built the first event generator.

Before connecting real machines, I am using a controlled generator to simulate telemetry events.

This lets me test:
- event ingestion
- TCP communication
- message framing
- event rate control
- future latency measurement

Low-latency engineering starts with controlled input.
```

---

## 22. Key Takeaways

- An event generator creates test events automatically.
- It helps us test the server without real machines.
- We used TCP to send events.
- We used newline-based framing to separate messages.
- Printing every event is okay for learning but not for benchmarking.
- This generator prepares us for latency measurement.
- EdgeFlux-Lite will use this idea before moving to real industrial protocols.

---

## 23. What Comes Next

In Step 7, we will learn:

```text
Measure latency of one message
```

We will add a timestamp to an event and calculate how long it took to reach the server.
