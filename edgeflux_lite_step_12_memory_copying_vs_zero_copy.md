# Step 12: Memory Copying vs Zero-Copy

## 1. Learning Goal

By the end of this step, you should understand the difference between copying data and zero-copy style access.

This is one of the most important concepts in low-latency systems.

For **EdgeFlux-Lite**, this matters because network systems receive bytes, parse bytes, pass bytes through queues, and publish bytes.

If we copy data unnecessarily at every stage, latency and CPU usage increase.

---

## 2. Simple Explanation

When data comes into a program, we can handle it in two ways.

### Copying approach

```text
Take original data
        ↓
Create a new copy
        ↓
Use the copied data
```

### Zero-copy style approach

```text
Take original data
        ↓
Use reference/view into original data
        ↓
Avoid creating a new copy
```

Zero-copy does not always mean absolutely zero copies everywhere.

It usually means:

> Avoid unnecessary copies in the hot path.

---

## 3. Real-World Analogy

Imagine someone gives you a document.

### Copying approach

You photocopy the whole document before reading one line.

That takes extra time and paper.

### Zero-copy style approach

You directly read the required line from the original document.

No photocopy is needed.

In software, copying memory is like photocopying data.

Sometimes it is needed.

Sometimes it is wasteful.

---

## 4. Why Copying Matters in Low-Latency Systems

Copying data costs:

```text
CPU cycles
memory bandwidth
cache space
allocation overhead
latency
```

One small copy may not matter.

But in high-frequency systems, repeated copies matter.

Example:

```text
100,000 events per second
5 unnecessary copies per event
```

That becomes:

```text
500,000 extra copies per second
```

This can increase p99 latency.

---

## 5. Copying in a Network Pipeline

A bad pipeline may look like this:

```text
Network buffer
    ↓ copy
String
    ↓ copy
Parsed object
    ↓ copy
Queue message
    ↓ copy
Publisher payload
```

A better pipeline tries to reduce unnecessary copies:

```text
Network buffer
    ↓ reference/slice
Parser reads from original bytes
    ↓
Event stores compact values
    ↓
Publisher reuses prepared buffer where possible
```

---

## 6. Important Rust Terms

### Owned value

An owned value owns its memory.

Example:

```rust
let message = String::from("temperature=72.5");
```

`message` owns the string memory.

### Reference

A reference borrows data without taking ownership.

Example:

```rust
let view = &message;
```

`view` does not own the data.

It only points to the original data.

### Slice

A slice is a view into part of a collection.

Example:

```rust
let bytes = b"temperature=72.5";
let temp_part = &bytes[12..];
```

`temp_part` does not copy the original bytes.

It is a view into them.

---

## 7. Rust Example 1: Copying String Data

Create a new Rust project:

```bash
cargo new edgeflux_copy_vs_zero_copy
cd edgeflux_copy_vs_zero_copy
```

Replace `src/main.rs` with this code:

```rust
// Start the program.
fn main() {
    // Create an owned String that stores one event message.
    let original_message = String::from("machine_id=press_01;temperature=72.5;status=running");

    // Create a full copy of the original string.
    let copied_message = original_message.clone();

    // Print the original message.
    println!("Original message: {}", original_message);

    // Print the copied message.
    println!("Copied message: {}", copied_message);
}
```

---

## 8. Explanation of Example 1

```rust
let original_message = String::from("machine_id=press_01;temperature=72.5;status=running");
```

This creates an owned string.

The data is stored on the heap.

```rust
let copied_message = original_message.clone();
```

This creates a full copy of the string data.

Now there are two separate string buffers in memory.

```text
original_message memory
copied_message memory
```

This is safe and sometimes useful.

But in a hot path, unnecessary cloning can add cost.

---

## 9. Rust Example 2: Borrowing Instead of Copying

Replace `src/main.rs` with this code:

```rust
// Start the program.
fn main() {
    // Create an owned String that stores one event message.
    let original_message = String::from("machine_id=press_01;temperature=72.5;status=running");

    // Borrow the original message without copying its data.
    let borrowed_message = &original_message;

    // Print the original message.
    println!("Original message: {}", original_message);

    // Print the borrowed message.
    println!("Borrowed message: {}", borrowed_message);
}
```

---

## 10. Explanation of Example 2

```rust
let borrowed_message = &original_message;
```

This does not copy the string contents.

It creates a reference.

The reference points to the original string.

Memory view:

```text
original_message owns data
borrowed_message points to same data
```

This is cheaper than cloning.

This is the basic idea behind avoiding copies.

---

## 11. Rust Example 3: Working with Bytes

Network systems receive bytes.

So let us use `Vec<u8>`.

Replace `src/main.rs` with this code:

```rust
// Start the program.
fn main() {
    // Create a byte vector that represents received network data.
    let packet: Vec<u8> = Vec::from("machine_id=press_01;temperature=72.5;status=running");

    // Create a slice that views the full packet without copying.
    let packet_view: &[u8] = &packet;

    // Create a slice that views only the machine_id section without copying.
    let machine_id_part: &[u8] = &packet_view[11..19];

    // Print the full packet as text.
    println!("Full packet: {}", String::from_utf8_lossy(packet_view));

    // Print the machine id slice as text.
    println!("Machine id slice: {}", String::from_utf8_lossy(machine_id_part));
}
```

---

## 12. Explanation of Example 3

```rust
let packet: Vec<u8> = Vec::from("machine_id=press_01;temperature=72.5;status=running");
```

This creates a byte vector.

In real TCP code, this data would come from the network.

```rust
let packet_view: &[u8] = &packet;
```

This creates a byte slice.

It does not copy the packet.

It only borrows the packet.

```rust
let machine_id_part: &[u8] = &packet_view[11..19];
```

This creates a slice into part of the packet.

It does not copy those bytes.

It only points to bytes inside the original packet.

```rust
String::from_utf8_lossy(packet_view)
```

This converts bytes into readable text for printing.

Important:

This is okay for learning and debugging.

But excessive conversion to strings in a hot path can add overhead.

---

## 13. What Is a Slice?

A slice is like a window into existing data.

Example:

```text
Original bytes:
machine_id=press_01;temperature=72.5

Slice:
press_01
```

The slice does not own the bytes.

It only says:

```text
Start here
End here
```

This is why slices are important for low-latency parsing.

---

## 14. Rust Example 4: Parsing Without Creating New Strings

Now we will parse a simple field using slices.

Replace `src/main.rs` with this code:

```rust
// Start the program.
fn main() {
    // Create a byte packet that represents one event.
    let packet: &[u8] = b"machine_id=press_01;temperature=72.5;status=running";

    // Extract machine id as a byte slice without copying.
    let machine_id = extract_field(packet, b"machine_id=").expect("machine_id not found");

    // Extract temperature as a byte slice without copying.
    let temperature = extract_field(packet, b"temperature=").expect("temperature not found");

    // Extract status as a byte slice without copying.
    let status = extract_field(packet, b"status=").expect("status not found");

    // Print machine id.
    println!("machine_id: {}", String::from_utf8_lossy(machine_id));

    // Print temperature.
    println!("temperature: {}", String::from_utf8_lossy(temperature));

    // Print status.
    println!("status: {}", String::from_utf8_lossy(status));
}

// Define a function that extracts a field value as a byte slice.
fn extract_field<'a>(packet: &'a [u8], key: &[u8]) -> Option<&'a [u8]> {
    // Find the start position of the key inside the packet.
    let key_start = find_subslice(packet, key)?;

    // Calculate where the field value starts.
    let value_start = key_start + key.len();

    // Find the end of the field value by looking for semicolon.
    let value_end = packet[value_start..]
        .iter()
        .position(|byte| *byte == b';')
        .map(|position| value_start + position)
        .unwrap_or(packet.len());

    // Return a slice that points to the field value.
    Some(&packet[value_start..value_end])
}

// Define a helper function that finds one byte slice inside another byte slice.
fn find_subslice(haystack: &[u8], needle: &[u8]) -> Option<usize> {
    // Return none if the needle is empty.
    if needle.is_empty() {
        return None;
    }

    // Search each possible window in the haystack.
    haystack
        .windows(needle.len())
        .position(|window| window == needle)
}
```

---

## 15. Explanation of Example 4

This example extracts field values without creating new owned strings.

The function:

```rust
extract_field(packet, b"machine_id=")
```

returns:

```rust
Option<&[u8]>
```

That means:

```text
Maybe a borrowed byte slice.
```

It does not return:

```rust
String
```

Why?

Because returning `String` would allocate and copy data.

Returning `&[u8]` gives a view into the original packet.

---

## 16. What Is This Lifetime Syntax?

You saw this:

```rust
fn extract_field<'a>(packet: &'a [u8], key: &[u8]) -> Option<&'a [u8]>
```

Do not panic.

Simple meaning:

```text
The returned slice lives as long as the packet slice.
```

The function returns a view into the original packet.

Rust needs to know that the returned data depends on the input packet.

This is one reason Rust is powerful for safe zero-copy style parsing.

It prevents returning references to invalid memory.

---

## 17. Why Not Always Use Zero-Copy?

Zero-copy is useful, but not always the right choice.

Sometimes copying is better.

Copy when:

```text
you need to store data longer than the original buffer
you need to send data to another thread safely
you need to modify data independently
you need a simpler design
you need ownership
```

Borrow/slice when:

```text
you only need temporary access
you are parsing inside the hot path
you want to avoid allocation
you want to inspect bytes without owning them
```

Professional engineers do not blindly avoid all copies.

They avoid unnecessary copies in critical paths.

---

## 18. Ownership and Safety

Rust forces us to think:

```text
Who owns this data?
Who is borrowing this data?
How long is the borrowed data valid?
```

This feels difficult at first.

But for low-latency systems, this is very useful.

Because Rust helps us avoid:

```text
use-after-free
dangling pointers
data races
unsafe shared mutation
```

In languages like C/C++, zero-copy parsing can be dangerous if memory lifetime is mishandled.

Rust makes this safer.

---

## 19. Copying vs Allocation

Copying and allocation are related but not exactly the same.

### Copying

Copying means moving bytes from one memory location to another.

### Allocation

Allocation means asking for memory, often from the heap.

Example:

```rust
let s = String::from("hello");
```

This usually allocates heap memory.

Example:

```rust
let copied = s.clone();
```

This allocates new memory and copies string bytes.

In hot paths, both allocation and copying can matter.

---

## 20. Low-Latency View

Low-latency systems try to reduce:

```text
heap allocations
large memory copies
temporary objects
string conversions
unnecessary parsing
```

But they also care about readability and correctness.

Bad low-latency style:

```text
Clone everything at every stage.
Convert bytes to String repeatedly.
Parse same field multiple times.
Allocate new buffers for every event.
```

Better low-latency style:

```text
Read bytes once.
Use slices where safe.
Parse only required fields.
Use compact event structures.
Reuse buffers where possible.
Measure before optimizing.
```

---

## 21. EdgeFlux-Lite Design Lesson

In EdgeFlux-Lite, incoming network data starts as bytes.

Future hot path:

```text
TCP receives bytes
        ↓
frame decoder finds message boundary
        ↓
parser reads fields from byte slice
        ↓
event structure stores compact values
        ↓
queue passes event to processor
```

We should avoid:

```text
bytes → String → copied String → parsed object → copied object
```

when not needed.

---

## 22. Important Warning About Premature Optimization

Do not try to make everything zero-copy from day one.

That will make learning harder.

Our approach:

```text
1. Make it correct.
2. Make it measurable.
3. Identify where copying hurts.
4. Optimize only the hot path.
```

This is professional.

---

## 23. Common Beginner Mistakes

### Mistake 1

```text
Thinking clone is always bad.
```

Clone is not always bad.

Unnecessary clone in hot path is bad.

### Mistake 2

```text
Thinking zero-copy means no copy anywhere.
```

Real systems may still copy at boundaries.

The goal is to avoid unnecessary copies.

### Mistake 3

```text
Returning references to data that will disappear.
```

Rust prevents this with lifetimes.

### Mistake 4

```text
Converting every network packet to String immediately.
```

This is easy but may be expensive in high-frequency systems.

---

## 24. Mini Practice Tasks

### Task 1

Run Example 1 and Example 2.

Observe that both print the same output, but one uses clone and one uses borrow.

### Task 2

In Example 3, change the slice range and extract `temperature`.

You need to calculate the byte positions.

### Task 3

In Example 4, add one more field:

```text
vibration=0.03
```

Extract and print it without creating a new `String`.

### Task 4

Modify `extract_field` to return `None` when a field is missing.

Test with a missing field like:

```text
pressure=
```

---

## 25. LinkedIn Learning Note

Later, you can convert this into a LinkedIn post:

```text
Today in EdgeFlux-Lite, I studied memory copying vs zero-copy style parsing.

In low-latency systems, performance is not only about algorithms.

Repeated memory copies, heap allocations, and string conversions can increase p99 latency.

The goal is not to avoid every copy blindly.

The goal is to avoid unnecessary copies in the hot path and measure the impact.
```

---

## 26. Key Takeaways

- Copying creates another copy of data.
- Borrowing uses a reference to existing data.
- A slice is a view into part of existing data.
- Network systems receive bytes.
- Parsing from byte slices can reduce copying.
- Zero-copy usually means avoiding unnecessary hot-path copies.
- Rust ownership and lifetimes make safe borrowing possible.
- Sometimes copying is necessary and correct.
- Professional low-latency design measures first and optimizes the hot path.

---

## 27. What Comes Next

In Step 13, we will learn:

```text
Binary protocol basics
```

We will understand why binary messages are usually faster and smaller than text messages, and how a simple binary event format can be designed.
