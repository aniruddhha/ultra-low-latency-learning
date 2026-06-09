# Step 5: Basic Rust TCP Server and Client

## 1. Learning Goal

By the end of this step, you should understand how a basic TCP server and TCP client work in Rust.

This is our first real step toward **event ingestion** in EdgeFlux-Lite.

In simple words:

```text
Client sends data
        ↓
Server receives data
        ↓
Server prints/processes data
```

Later, the client can behave like a PLC, sensor, or machine simulator.

The server can become EdgeFlux-Lite.

---

## 2. Why TCP Matters

TCP stands for **Transmission Control Protocol**.

It is one of the most common ways computers send reliable data to each other over a network.

Many industrial and backend systems use TCP-based communication.

Examples:

```text
Modbus TCP
OPC UA over TCP
Custom binary protocols
Database connections
HTTP
gRPC over HTTP/2
WebSocket after HTTP upgrade
```

For EdgeFlux-Lite, learning TCP helps us understand how data enters a low-latency system.

---

## 3. Simple Explanation

A TCP system usually has two sides:

```text
Server
Client
```

The server waits for connections.

The client connects to the server and sends data.

Example:

```text
TCP Server:
I am listening on port 9000.

TCP Client:
I am connecting to localhost:9000 and sending a message.

TCP Server:
I received the message.
```

---

## 4. Real-World Analogy

Think of a phone call.

The server is like a person waiting for calls.

The client is like a person making the call.

```text
Server opens phone line
        ↓
Client calls server
        ↓
Connection is established
        ↓
Client speaks message
        ↓
Server hears message
```

TCP gives us a reliable connection between both sides.

---

## 5. How This Connects to EdgeFlux-Lite

In EdgeFlux-Lite, we need to receive events from external sources.

Example:

```text
PLC / sensor / simulator
        ↓
TCP connection
        ↓
EdgeFlux-Lite ingestion server
        ↓
Decode event
        ↓
Measure latency
        ↓
Process event
```

Before learning Modbus TCP or OPC UA, we first learn basic TCP.

This helps us understand the foundation.

---

## 6. Project Setup

Create a new Rust project:

```bash
cargo new edgeflux_tcp_basics
cd edgeflux_tcp_basics
```

Inside `src`, we will create two files:

```text
src/bin/server.rs
src/bin/client.rs
```

The folder structure should look like this:

```text
edgeflux_tcp_basics/
    Cargo.toml
    src/
        bin/
            server.rs
            client.rs
```

Why `src/bin`?

Because Rust allows multiple executable programs in one project when we put files inside `src/bin`.

This lets us run the server and client separately.

---

## 7. TCP Server Code

Create this file:

```text
src/bin/server.rs
```

Add this code:

```rust
// Bring TcpListener into the program so this file can create a TCP server.
use std::net::TcpListener;

// Bring Read into the program so the server can read bytes from the client connection.
use std::io::Read;

// Start the server program.
fn main() {
    // Create a TCP server that listens on local machine port 9000.
    let listener = TcpListener::bind("127.0.0.1:9000")
        .expect("Failed to bind TCP server to 127.0.0.1:9000");

    // Print a message so we know the server started successfully.
    println!("EdgeFlux TCP server listening on 127.0.0.1:9000");

    // Wait for incoming client connections one by one.
    for stream_result in listener.incoming() {
        // Convert the connection result into an actual TCP stream or stop with an error message.
        let mut stream = stream_result.expect("Failed to accept client connection");

        // Print a message when a client connects.
        println!("Client connected");

        // Create a fixed-size byte buffer to store incoming data.
        let mut buffer = [0_u8; 1024];

        // Read bytes from the client into the buffer.
        let bytes_read = stream
            .read(&mut buffer)
            .expect("Failed to read data from client");

        // Convert the received bytes into readable text.
        let message = String::from_utf8_lossy(&buffer[..bytes_read]);

        // Print the received message.
        println!("Received message: {}", message);
    }
}
```

---

## 8. TCP Client Code

Create this file:

```text
src/bin/client.rs
```

Add this code:

```rust
// Bring TcpStream into the program so this file can connect to the TCP server.
use std::net::TcpStream;

// Bring Write into the program so the client can send bytes to the server.
use std::io::Write;

// Start the client program.
fn main() {
    // Connect to the TCP server running on local machine port 9000.
    let mut stream = TcpStream::connect("127.0.0.1:9000")
        .expect("Failed to connect to TCP server");

    // Create a message that represents one machine event.
    let message = "machine_id=press_01;temperature=72.5;status=running";

    // Send the message bytes to the server.
    stream
        .write_all(message.as_bytes())
        .expect("Failed to send message to server");

    // Print confirmation that the client sent the message.
    println!("Client sent message: {}", message);
}
```

---

## 9. How to Run

Open two terminal windows.

### Terminal 1: Start Server

Run:

```bash
cargo run --bin server
```

Expected server output:

```text
EdgeFlux TCP server listening on 127.0.0.1:9000
```

Keep this terminal running.

### Terminal 2: Start Client

Run:

```bash
cargo run --bin client
```

Expected client output:

```text
Client sent message: machine_id=press_01;temperature=72.5;status=running
```

Now check Terminal 1 again.

Expected server output:

```text
Client connected
Received message: machine_id=press_01;temperature=72.5;status=running
```

---

## 10. What Is Happening Internally?

The server starts first.

```text
Server listens on 127.0.0.1:9000
```

The client connects.

```text
Client connects to server
```

The client sends a text message.

```text
machine_id=press_01;temperature=72.5;status=running
```

The server reads the bytes.

The server converts bytes into readable text.

The server prints the message.

This is the simplest form of event ingestion.

---

## 11. Line-by-Line Explanation: Server

```rust
use std::net::TcpListener;
```

This imports `TcpListener`.

`TcpListener` allows our program to listen for TCP connections.

```rust
use std::io::Read;
```

This imports the `Read` trait.

A trait is like a capability.

`Read` gives the TCP stream the ability to read incoming bytes.

```rust
fn main() {
```

This is where the server program starts.

```rust
let listener = TcpListener::bind("127.0.0.1:9000")
```

This creates a TCP server on IP address `127.0.0.1` and port `9000`.

`127.0.0.1` means local machine.

Port `9000` is like a door number for the application.

```rust
.expect("Failed to bind TCP server to 127.0.0.1:9000");
```

If the server cannot start, this prints an error and stops the program.

Common reason:

```text
Port 9000 is already used by another program.
```

```rust
for stream_result in listener.incoming() {
```

This waits for incoming client connections.

Each connection becomes a stream.

A stream is a two-way communication channel between client and server.

```rust
let mut stream = stream_result.expect("Failed to accept client connection");
```

This extracts the TCP stream from the result.

We use `mut` because reading from the stream changes its internal state.

```rust
let mut buffer = [0_u8; 1024];
```

This creates a byte buffer with 1024 slots.

Each slot can hold one byte.

The server will store incoming data in this buffer.

```rust
let bytes_read = stream.read(&mut buffer)
```

This reads data from the client into the buffer.

It returns how many bytes were actually read.

```rust
let message = String::from_utf8_lossy(&buffer[..bytes_read]);
```

This converts the received bytes into readable text.

`&buffer[..bytes_read]` means:

```text
Use only the part of the buffer that contains actual received data.
```

```rust
println!("Received message: {}", message);
```

This prints the received message.

---

## 12. Line-by-Line Explanation: Client

```rust
use std::net::TcpStream;
```

This imports `TcpStream`.

`TcpStream` allows the client to connect to a TCP server.

```rust
use std::io::Write;
```

This imports the `Write` trait.

`Write` gives the TCP stream the ability to send bytes.

```rust
let mut stream = TcpStream::connect("127.0.0.1:9000")
```

This connects the client to the server running on local machine port 9000.

```rust
let message = "machine_id=press_01;temperature=72.5;status=running";
```

This creates a simple machine event as text.

Later, we will replace this text message with structured and binary event formats.

```rust
stream.write_all(message.as_bytes())
```

This converts the message into bytes and sends all bytes to the server.

Network communication sends bytes, not Rust strings directly.

```rust
println!("Client sent message: {}", message);
```

This confirms that the client sent the message.

---

## 13. Important Concept: Everything Is Bytes

Over TCP, data is sent as bytes.

Even this text:

```text
temperature=72.5
```

is sent as bytes internally.

Later, we will learn:

```text
Text protocol
Binary protocol
Serialization
Deserialization
Zero-copy parsing
```

For now, remember:

> Network systems move bytes.

---

## 14. Important Concept: TCP Is a Stream

TCP is not message-based.

TCP is stream-based.

This means TCP does not automatically understand message boundaries.

If a client sends:

```text
event1
event2
event3
```

The server may receive it as:

```text
event1event2event3
```

Or:

```text
event1ev
```

then later:

```text
ent2event3
```

This is normal TCP behavior.

For beginner learning, our example works because we send one small message and read once.

Later, we must design message framing.

---

## 15. What Is Message Framing?

Message framing means deciding where one message starts and ends.

Examples:

```text
Newline-based framing:
event1\n
event2\n

Length-prefixed framing:
[message length][message bytes]

Fixed-size framing:
Every message is exactly 64 bytes
```

In low-latency systems, framing design matters.

We will learn it later.

---

## 16. Low-Latency View of This Example

This example is simple and not yet low latency.

But it introduces important components:

```text
TCP connection
Byte buffer
Read operation
Write operation
Message receive path
```

Later, we will measure:

```text
Time to receive
Time to decode
Time to queue
Time to process
Time to publish
```

This is how this simple TCP example grows into EdgeFlux-Lite.

---

## 17. Common Beginner Mistakes

### Mistake 1

```text
Thinking TCP sends complete messages.
```

TCP sends a stream of bytes, not complete messages.

### Mistake 2

```text
Assuming one read equals one message.
```

This is not always true.

### Mistake 3

```text
Using text format forever.
```

Text is easy to learn, but binary formats are usually better for low-latency systems.

We start with text only for understanding.

### Mistake 4

```text
Putting heavy processing directly inside connection handling.
```

Later, we will move processing into a pipeline.

---

## 18. Mini Practice Task

Try changing the client message.

Example:

```rust
let message = "machine_id=cnc_02;rpm=1500;status=idle";
```

Run the client again.

Observe the server output.

Then try sending a longer message.

Example:

```rust
let message = "machine_id=welding_01;current=220;voltage=24;status=active;operator=shift_a";
```

Observe that the server still receives it.

---

## 19. EdgeFlux-Lite Design Lesson

This is the first version of our ingestion idea:

```text
Machine simulator client
        ↓
TCP server
        ↓
Read bytes
        ↓
Print message
```

Later, this will become:

```text
Machine simulator / protocol adapter
        ↓
TCP ingestion
        ↓
Frame decoder
        ↓
Event parser
        ↓
Latency timestamp
        ↓
Queue
        ↓
Processor
        ↓
Publisher
```

We are building from first principles.

---

## 20. LinkedIn Learning Note

Later, you can convert this into a post:

```text
Started building the ingestion foundation for EdgeFlux-Lite.

Before jumping into complex protocols, I am building the basics:
- TCP server
- TCP client
- byte buffers
- message receive path
- understanding stream-based communication

Low-latency systems start with understanding how data enters the process.
```

---

## 21. Key Takeaways

- TCP lets two programs communicate over a network.
- A server listens for connections.
- A client connects and sends data.
- TCP sends bytes, not Rust strings directly.
- TCP is stream-based, not message-based.
- One read does not always mean one complete message.
- Message framing will be needed later.
- This TCP example is the first foundation for EdgeFlux-Lite ingestion.

---

## 22. What Comes Next

In Step 6, we will learn:

```text
Simple event generator
```

Instead of manually sending one message, we will generate many machine events.

That will prepare us for real latency measurement.
