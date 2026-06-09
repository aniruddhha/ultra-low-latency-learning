# Step 12: Memory Copying vs Zero-Copy — Corrected Version

## Important Correction

You correctly noticed a contradiction in the earlier version.

This line was used for printing:

```rust
println!("machine_id: {}", String::from_utf8_lossy(machine_id));
```

That line should **not** be treated as hot-path zero-copy logic.

`String::from_utf8_lossy` returns `Cow<str>`:

```text
If bytes are valid UTF-8:
It can return a borrowed view without allocating.

If bytes are invalid UTF-8:
It may allocate a new owned string to replace invalid bytes.
```

Also, `println!` itself is slow and should not be inside a serious low-latency hot path.

So the corrected teaching is:

```text
Parsing with &[u8] slices = zero-copy style.
Debug printing / human-readable conversion = outside hot path.
```

---

## 1. Learning Goal

By the end of this step, you should understand the difference between:

```text
copying data
```

and

```text
zero-copy style access
```

For EdgeFlux-Lite, this matters because network systems receive bytes, parse bytes, pass bytes through queues, and publish bytes.

If we copy data unnecessarily at every stage, latency and CPU usage increase.

---

## 2. Simple Explanation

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

Zero-copy usually means:

> Avoid unnecessary copies in the hot path.

It does not mean zero copies everywhere in the entire program.

---

## 3. Why Copying Matters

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
=
500,000 extra copies per second
```

This can increase p99 latency.

---

## 4. Important Rust Terms

### Owned value

```rust
let message = String::from("temperature=72.5");
```

`message` owns its memory.

### Reference

```rust
let view = &message;
```

`view` borrows the data.

It does not own or copy it.

### Slice

```rust
let bytes = b"temperature=72.5";
let temp_part = &bytes[12..];
```

`temp_part` is a view into existing bytes.

It does not copy the original bytes.

---

## 5. Example 1: Copying String Data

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

### Explanation

```rust
let copied_message = original_message.clone();
```

This creates a full copy of the string data.

Now there are two separate buffers:

```text
original_message memory
copied_message memory
```

This is sometimes useful, but unnecessary cloning in a hot path can add cost.

---

## 6. Example 2: Borrowing Instead of Copying

```rust
// Start the program.
fn main() {
    // Create an owned String that stores one event message.
    let original_message = String::from("machine_id=press_01;temperature=72.5;status=running");

    // Borrow the original message without copying its data.
    let borrowed_message = &original_message;

    // Print the original message.
    println!("Original message: {}", original_message);

    // Print the borrowed message for learning/debugging only.
    println!("Borrowed message: {}", borrowed_message);
}
```

### Explanation

```rust
let borrowed_message = &original_message;
```

This creates a reference.

It does not copy the string contents.

Memory view:

```text
original_message owns data
borrowed_message points to same data
```

---

## 7. Example 3: Working with Bytes and Slices

Network systems receive bytes, so now we use `Vec<u8>`.

```rust
// Start the program.
fn main() {
    // Create a byte vector that represents received network data.
    let packet: Vec<u8> = Vec::from("machine_id=press_01;temperature=72.5;status=running");

    // Create a slice that views the full packet without copying.
    let packet_view: &[u8] = &packet;

    // Create a slice that views only the machine_id section without copying.
    let machine_id_part: &[u8] = &packet_view[11..19];

    // Compare the slice directly as bytes without creating a String.
    if machine_id_part == b"press_01" {
        // Debug print only. Do not benchmark hot path with println.
        println!("machine_id matched");
    }
}
```

### Explanation

```rust
let machine_id_part: &[u8] = &packet_view[11..19];
```

This creates a slice into the original packet.

It does not copy those bytes.

This is the zero-copy style part.

The `println!` line is only for learning/debugging.

---

## 8. Example 4: Parsing Without Creating New Strings

This version extracts fields as byte slices and avoids creating new `String` values in the hot path.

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

    // Compare machine id as bytes without creating a String.
    if machine_id == b"press_01" {
        println!("machine_id matched expected byte value");
    }

    // Compare status as bytes without creating a String.
    if status == b"running" {
        println!("status matched expected byte value");
    }

    // Parse temperature only when numeric business logic needs it.
    let temperature_value = parse_temperature(temperature).expect("invalid temperature");

    // Debug print only. This is not part of a real benchmark hot path.
    println!("temperature numeric value: {}", temperature_value);
}

// Extract a field value as a borrowed byte slice.
fn extract_field<'a>(packet: &'a [u8], key: &[u8]) -> Option<&'a [u8]> {
    // Find the start position of the key inside the packet.
    let key_start = find_subslice(packet, key)?;

    // Calculate where the field value starts.
    let value_start = key_start + key.len();

    // Find the end of the field by looking for semicolon.
    let value_end = packet[value_start..]
        .iter()
        .position(|byte| *byte == b';')
        .map(|position| value_start + position)
        .unwrap_or(packet.len());

    // Return a slice pointing into the original packet.
    Some(&packet[value_start..value_end])
}

// Find one byte slice inside another byte slice.
fn find_subslice(haystack: &[u8], needle: &[u8]) -> Option<usize> {
    // Return none if the search pattern is empty.
    if needle.is_empty() {
        return None;
    }

    // Search all same-sized windows for the target bytes.
    haystack
        .windows(needle.len())
        .position(|window| window == needle)
}

// Parse temperature bytes into f64 without creating a String.
fn parse_temperature(value: &[u8]) -> Option<f64> {
    // Convert bytes to borrowed str if they are valid UTF-8.
    let value_as_str = std::str::from_utf8(value).ok()?;

    // Parse borrowed str into f64.
    value_as_str.parse::<f64>().ok()
}
```

---

## 9. Why This Version Is More Correct

The extracted values remain borrowed byte slices:

```rust
&[u8]
```

We compare directly with byte literals:

```rust
machine_id == b"press_01"
status == b"running"
```

For numeric parsing:

```rust
std::str::from_utf8(value)
```

returns a borrowed `&str` if the bytes are valid UTF-8.

It does not create a new `String`.

Then:

```rust
parse::<f64>()
```

creates a numeric value, which is required if business logic needs a number.

---

## 10. Important Rule

In a learning program, printing is okay.

In a benchmark or hot path, avoid:

```text
println! per event
String conversion per event
Debug formatting per event
Lossy UTF-8 conversion per event
Heap allocation per event
```

Better benchmark style:

```text
parse bytes
compare bytes
update counters
store metrics
print summary only
```

---

## 11. Why Not Always Use Zero-Copy?

Sometimes copying is correct.

Copy when:

```text
you need to store data longer than the original buffer
you need to send data to another thread safely
you need to modify data independently
you need ownership
you need simpler and safer design
```

Borrow/slice when:

```text
you only need temporary access
you are parsing inside the hot path
you want to avoid allocation
you want to inspect bytes without owning them
```

Professional engineers do not blindly avoid every copy.

They avoid unnecessary copies in critical paths.

---

## 12. Key Takeaways

- Your observation was correct: debug conversion/printing must not be treated as hot-path zero-copy logic.
- `String::from_utf8_lossy` can allocate if bytes are invalid UTF-8.
- `println!` is slow and should not be used per event during benchmarking.
- Zero-copy parsing should keep data as borrowed slices like `&[u8]`.
- Byte comparison like `machine_id == b"press_01"` avoids creating a `String`.
- `std::str::from_utf8` can create a borrowed `&str` without allocation.
- Zero-copy means avoiding unnecessary hot-path copies, not banning every copy everywhere.
- Correctness first, measurement second, optimization third.

---

## 13. What Comes Next

In Step 13, we will learn:

```text
Binary protocol basics
```

Binary protocols will reduce message size and avoid expensive text parsing.
