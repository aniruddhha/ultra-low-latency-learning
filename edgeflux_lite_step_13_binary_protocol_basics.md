# Step 13: Binary Protocol Basics

## 1. Learning Goal

By the end of this step, you should understand what a binary protocol is, why binary messages are often used in low-latency systems, and how to design a very small binary event format in Rust.

This step builds directly on Step 12.

In Step 12, we learned:

```text
text message parsing can create overhead
byte slices can avoid unnecessary copies
```

In this step, we will go further:

```text
Instead of sending text like temperature=72.5,
we will encode values directly as bytes.
```

This is an important concept for **EdgeFlux-Lite**.

---

## 2. Simple Explanation

A protocol is a rule for how data is formatted and understood.

A text protocol sends human-readable text.

Example:

```text
event_id=1;machine_id=press_01;temperature=72.5;status=running
```

A binary protocol sends compact bytes.

Example conceptual layout:

```text
[event_id][machine_id][temperature][status]
```

Each field has a fixed byte position or a clear encoded structure.

---

## 3. Real-World Analogy

Imagine writing a form.

### Text style

```text
Name: Sam
Age: 37
City: Pune
```

Easy for humans to read.

### Binary style

```text
[03][S][a][m][25][04][P][u][n][e]
```

Not friendly for humans.

But smaller and easier for computers to process if the format is well designed.

---

## 4. Why Binary Protocols Are Used

Binary protocols are common in performance-sensitive systems because they can reduce:

```text
message size
text parsing overhead
string allocation
CPU work
network bandwidth
latency
```

Text is easier for humans.

Binary is often better for machines.

---

## 5. Text vs Binary Example

Text message:

```text
event_id=1001;temperature=72.5;status=1
```

This contains field names and separators:

```text
event_id=
temperature=
status=
;
```

Binary message can store only the actual values:

```text
event_id as 8 bytes
temperature as 8 bytes
status as 1 byte
```

No field names are repeated per event.

---

## 6. Example Binary Event Format

We will design a tiny binary event.

Fields:

| Field | Type | Size |
|---|---:|---:|
| event_id | u64 | 8 bytes |
| temperature | f64 | 8 bytes |
| status | u8 | 1 byte |

Total size:

```text
8 + 8 + 1 = 17 bytes
```

So every event is exactly 17 bytes.

That is called a fixed-size binary message.

---

## 7. Why Fixed-Size Messages Are Simple

With fixed-size messages, the decoder knows exact positions.

```text
Bytes 0..8   = event_id
Bytes 8..16  = temperature
Byte 16      = status
```

This means:

```text
No searching for semicolon
No string splitting
No field name matching
No repeated key text
```

This is much easier for a computer to decode quickly.

---

## 8. Important Concept: Endianness

When numbers are stored as bytes, byte order matters.

This is called endianness.

Example number:

```text
0x12345678
```

Can be stored as:

```text
Big-endian:    12 34 56 78
Little-endian: 78 56 34 12
```

For network protocols, many systems use big-endian, also called network byte order.

Rust gives methods like:

```rust
to_be_bytes()
from_be_bytes()
```

`be` means big-endian.

In our example, we will use big-endian for clarity.

---

## 9. Rust Project Setup

Create a new Rust project:

```bash
cargo new edgeflux_binary_protocol_basics
cd edgeflux_binary_protocol_basics
```

Replace:

```text
src/main.rs
```

with the code below.

---

## 10. Rust Code: Encode and Decode a Binary Event

```rust
// Define the fixed size of one binary event message.
const EVENT_SIZE: usize = 17;

// Define a simple event structure.
#[derive(Debug)]
struct Event {
    // Store unique event id.
    event_id: u64,

    // Store machine temperature.
    temperature: f64,

    // Store machine status as a small numeric code.
    status: u8,
}

// Start the program.
fn main() {
    // Create one sample event.
    let event = Event {
        event_id: 1001,
        temperature: 72.5,
        status: 1,
    };

    // Encode the event into binary bytes.
    let encoded = encode_event(&event);

    // Print encoded bytes for learning/debugging only.
    println!("Encoded bytes: {:?}", encoded);

    // Decode the binary bytes back into an Event.
    let decoded = decode_event(&encoded).expect("failed to decode event");

    // Print decoded event for learning/debugging only.
    println!("Decoded event: {:?}", decoded);
}

// Encode an Event into a fixed-size byte array.
fn encode_event(event: &Event) -> [u8; EVENT_SIZE] {
    // Create a fixed-size byte array initialized with zero values.
    let mut buffer = [0_u8; EVENT_SIZE];

    // Convert event_id into 8 big-endian bytes.
    let event_id_bytes = event.event_id.to_be_bytes();

    // Convert temperature into 8 big-endian bytes.
    let temperature_bytes = event.temperature.to_be_bytes();

    // Copy event_id bytes into positions 0 to 7.
    buffer[0..8].copy_from_slice(&event_id_bytes);

    // Copy temperature bytes into positions 8 to 15.
    buffer[8..16].copy_from_slice(&temperature_bytes);

    // Store status in position 16.
    buffer[16] = event.status;

    // Return the filled binary message.
    buffer
}

// Decode a fixed-size byte slice into an Event.
fn decode_event(buffer: &[u8]) -> Option<Event> {
    // Check whether the buffer has exactly the expected event size.
    if buffer.len() != EVENT_SIZE {
        return None;
    }

    // Create an 8-byte array for event_id.
    let event_id_bytes: [u8; 8] = buffer[0..8].try_into().ok()?;

    // Create an 8-byte array for temperature.
    let temperature_bytes: [u8; 8] = buffer[8..16].try_into().ok()?;

    // Convert event_id bytes back into u64.
    let event_id = u64::from_be_bytes(event_id_bytes);

    // Convert temperature bytes back into f64.
    let temperature = f64::from_be_bytes(temperature_bytes);

    // Read status from byte position 16.
    let status = buffer[16];

    // Return decoded Event.
    Some(Event {
        event_id,
        temperature,
        status,
    })
}
```

---

## 11. Expected Output

Your output may look like this:

```text
Encoded bytes: [0, 0, 0, 0, 0, 0, 3, 233, 64, 82, 32, 0, 0, 0, 0, 0, 1]
Decoded event: Event { event_id: 1001, temperature: 72.5, status: 1 }
```

The encoded bytes are not human-friendly.

But the computer can decode them quickly because the format is fixed.

---

## 12. Line-by-Line Explanation

```rust
const EVENT_SIZE: usize = 17;
```

This defines the exact size of one binary event.

Our event is always 17 bytes.

---

```rust
struct Event {
```

This defines the event structure used by our Rust program.

The binary message is the network/storage representation.

The `Event` struct is the in-memory representation.

---

```rust
event_id: u64,
```

This stores event id as an unsigned 64-bit integer.

It uses 8 bytes.

---

```rust
temperature: f64,
```

This stores temperature as a 64-bit floating point number.

It uses 8 bytes.

---

```rust
status: u8,
```

This stores machine status as one byte.

Example:

```text
0 = stopped
1 = running
2 = fault
```

---

```rust
let encoded = encode_event(&event);
```

This converts the event struct into binary bytes.

---

```rust
let decoded = decode_event(&encoded).expect("failed to decode event");
```

This converts binary bytes back into an event struct.

---

```rust
let mut buffer = [0_u8; EVENT_SIZE];
```

This creates a fixed-size byte array.

No heap allocation is needed for this buffer.

---

```rust
event.event_id.to_be_bytes();
```

This converts the event id into big-endian bytes.

---

```rust
buffer[0..8].copy_from_slice(&event_id_bytes);
```

This copies exactly 8 bytes into the buffer.

This is a controlled copy into the final encoded message.

Zero-copy does not mean no copying during serialization.

It means avoiding unnecessary copies.

Encoding into a network buffer is often necessary.

---

```rust
buffer[16] = event.status;
```

This stores the status byte at the final position.

---

```rust
let event_id_bytes: [u8; 8] = buffer[0..8].try_into().ok()?;
```

This takes bytes 0 to 7 and converts them into an 8-byte array.

`from_be_bytes` needs an exact `[u8; 8]` array.

---

```rust
Some(Event { ... })
```

This returns the decoded event.

---

## 13. Why Binary Can Be Faster Than Text

Text parsing often requires:

```text
searching for separators
checking field names
converting digits from text to numbers
allocating strings
handling variable lengths
```

Binary decoding can be:

```text
read exact bytes
convert bytes into number
move to next field
```

This is usually less CPU work.

---

## 14. Why Binary Is Smaller

Text version:

```text
event_id=1001;temperature=72.5;status=1
```

This has many extra characters.

Binary version:

```text
17 bytes fixed
```

For high-frequency telemetry, smaller messages reduce network bandwidth and memory movement.

---

## 15. But Binary Has Disadvantages

Binary protocols are not always better.

Disadvantages:

```text
harder for humans to read
harder to debug manually
requires strict documentation
versioning must be planned
field order matters
endianness must be agreed
bad decoding can corrupt meaning
```

Text is easier when:

```text
debuggability matters more than performance
message volume is low
human inspection is important
systems are loosely coupled
```

Binary is better when:

```text
message volume is high
latency matters
bandwidth matters
CPU overhead matters
format is stable
```

---

## 16. Important Design Concept: Schema

A binary protocol needs a schema.

Schema means:

```text
clear definition of fields, types, sizes, and order
```

Our schema:

```text
Event size: 17 bytes

0..8    event_id      u64 big-endian
8..16   temperature   f64 big-endian
16      status        u8
```

Without this schema, the receiver cannot understand the bytes.

---

## 17. Important Design Concept: Versioning

Real binary protocols need versioning.

Why?

Because the message format may change later.

Example v1:

```text
event_id
temperature
status
```

Example v2:

```text
event_id
temperature
vibration
status
```

If the receiver expects v1 but receives v2, decoding can break.

A common solution is to include a version byte:

```text
version
message_type
payload
```

We will add this later.

---

## 18. Important Design Concept: Message Type

A system may have different message types.

Examples:

```text
TelemetryEvent
HeartbeatEvent
AlertEvent
CommandEvent
AcknowledgementEvent
```

A binary protocol often includes message type:

```text
message_type = 1 means telemetry
message_type = 2 means heartbeat
message_type = 3 means alert
```

For now, we only have one event type.

---

## 19. Fixed-Size vs Variable-Size Messages

### Fixed-size message

Every message has same size.

Example:

```text
17 bytes per event
```

Pros:

```text
simple
fast to decode
easy to calculate boundaries
```

Cons:

```text
wastes space if fields are optional
difficult for strings
less flexible
```

### Variable-size message

Message size changes depending on content.

Example:

```text
machine_id length can change
payload length can change
```

Pros:

```text
flexible
supports strings and optional fields
```

Cons:

```text
more complex
needs length fields
harder to decode
```

Low-latency systems often prefer fixed-size or carefully length-prefixed formats.

---

## 20. Where Is Zero-Copy Here?

Encoding an event into bytes requires writing values into a buffer.

That is not fully zero-copy.

But the decoder can read from byte slices without creating strings.

Example:

```rust
let event_id_bytes: [u8; 8] = buffer[0..8].try_into().ok()?;
```

This still creates a small stack array for conversion.

Later, we can discuss more advanced parsing approaches.

For now, the important point is:

```text
Binary protocol avoids repeated text parsing and string allocation.
```

---

## 21. Low-Latency View

Text pipeline:

```text
receive bytes
convert to String
split by semicolon
find field names
parse text numbers
create event
```

Binary pipeline:

```text
receive bytes
read exact byte positions
convert bytes to numbers
create event
```

The binary pipeline is usually more predictable.

Predictability is important for p99 latency.

---

## 22. EdgeFlux-Lite Design Lesson

Future EdgeFlux-Lite internal message may look like:

```text
version: u8
message_type: u8
event_id: u64
timestamp_nanos: u128
machine_id: u32
tag_id: u32
value_type: u8
value: f64
status: u8
```

This would be a compact binary event.

Instead of repeatedly sending:

```text
machine_id=press_01;temperature=72.5;status=running
```

we can send compact numeric values:

```text
machine_id = 101
tag_id = 5
value = 72.5
status = 1
```

This is more low-latency friendly.

---

## 23. Common Beginner Mistakes

### Mistake 1

```text
Thinking binary means automatically ultra-low latency.
```

No. Bad binary design can still be slow.

---

### Mistake 2

```text
Not documenting the binary layout.
```

Without schema documentation, binary protocols become dangerous.

---

### Mistake 3

```text
Ignoring endianness.
```

Sender and receiver must agree on byte order.

---

### Mistake 4

```text
Changing binary format without versioning.
```

This can break old clients.

---

### Mistake 5

```text
Using binary too early when debugging is still difficult.
```

Text format is useful during learning and early development.

---

## 24. Mini Practice Tasks

### Task 1

Change temperature to:

```rust
temperature: 88.25
```

Run again and observe decoded output.

---

### Task 2

Change status to:

```rust
status: 2
```

Assume:

```text
2 = fault
```

Run again.

---

### Task 3

Add a new field:

```rust
vibration: f64
```

Update:

```text
EVENT_SIZE
encode_event
decode_event
Event struct
```

Expected size:

```text
8 + 8 + 8 + 1 = 25 bytes
```

---

### Task 4

Add a version byte at the start.

New layout:

```text
0       version      u8
1..9    event_id     u64
9..17   temperature  f64
17      status       u8
```

Expected size:

```text
18 bytes
```

---

## 25. LinkedIn Learning Note

Later, you can convert this into a LinkedIn post:

```text
In EdgeFlux-Lite, I started exploring binary protocol design.

Text messages are easy to debug, but they carry repeated field names and require parsing.

Binary messages are compact and more predictable:
- fixed field sizes
- direct numeric encoding
- less parsing overhead
- smaller payloads
- better fit for low-latency pipelines

The goal is not to use binary blindly.
The goal is to reduce unnecessary CPU work and improve p99 predictability.
```

---

## 26. Key Takeaways

- A protocol defines how data is formatted and understood.
- Text protocols are human-readable but often larger and slower to parse.
- Binary protocols are compact and machine-friendly.
- Fixed-size binary messages are simple and fast to decode.
- Endianness defines byte order.
- Network byte order usually means big-endian.
- Binary protocols need schema documentation.
- Real protocols need versioning and message types.
- Binary does not automatically guarantee low latency.
- Binary format helps reduce parsing overhead and message size.
- EdgeFlux-Lite can use binary event format for internal low-latency processing.

---

## 27. What Comes Next

In Step 14, we will learn:

```text
Lock-free concepts slowly
```

We will understand why locks can hurt latency, what lock-free means conceptually, and why we must approach it carefully instead of jumping into unsafe advanced code.
