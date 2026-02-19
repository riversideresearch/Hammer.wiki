This example builds a complete structural validator for **DNS packets (RFC 1035)** using Hammer. By the end, you'll have a working parser that accepts or rejects raw DNS messages based purely on grammar correctness and protocol constraints.

Unlike many DNS implementations, this example focuses strictly on **validation**, not semantic extraction. If the packet is structurally correct, it passes. If any invariant is violated, parsing fails.

> **Prerequisites:** Make sure you've completed Getting Started and have Hammer installed.

---

## The DNS Protocol

DNS maps human-readable domain names (like `example.com`) to machine-readable records (like IPv4 or IPv6 addresses).

A DNS message consists of:

1. A **12-byte header**
2. A **variable-length body** containing:
   - Questions
   - Answers
   - Authority records
   - Additional records

### DNS Header Format
```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                ID             |QR|Opcode|  DNS Flags  | RCode |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|         Total Questions       |         Total Answers         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Total Auth Resource Record   |  Total Add'l Resource Record  |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

**Note** The flags section constists of :
- AA (Authoritative Answer) - 1 bit: Defines operation type
- TC (Truncated) - 1 bit: Indicated message was truncated
- RD (Recursion Desired) - 1 bit: Client requests recursive resolution
- RA (Recursion Available) - 1 bit: Server indicated it supports recursion
- Z (Reserved) - 3 bits: Always set to 0

---

### DNS Name Encoding

DNS names are encoded as:

- One or more **labels**
- Each label is length-prefixed
- Terminated with `0x00`

Example:
```
03 'w' 'w' 'w'
07 'e' 'x' 'a' 'm' 'p' 'l' 'e'
03 'c' 'o' 'm'
00
```


DNS also supports **compression pointers**:
```
11xxxxxx xxxxxxxx
```

- The top two bits must be `11`
- The remaining 14 bits are an offset from the start of the DNS message

Example:
```
C0 0C
```

This means “jump to byte offset 12”.

---

### Why DNS Is a Good Hammer Example

DNS exercises a wide range of Hammer features:

- **Sub-byte fields** — QR, Opcode, and flag bits require `h_bits`
- **Reserved bit validation** — Z bits must be zero (`h_attr_bool`)
- **Length-prefixed data** — Labels and RDATA use `h_length_value`
- **Pointer validation** — Compression requires contextual checks (`h_tell`)
- **Repetition controlled by header counts** — `h_repeat_n`
- **Alternatives in grammar** — Names may be label-based or pointer-based (`h_choice`)
- **Context storage** — Section counts are saved using `h_action`

DNS provides real-world complexity without requiring external state.

---

## Project Structure
```
dns_parser/
├── main.c # Entry point: reads input and runs the parser
├── dns.c # DNS protocol grammar defined with Hammer
├── dns.h # DNSContext and parser prototypes
├── bad_packet.bin # Structually invalid test packet
├── good_packet.bin # Structually valid test packet
└── Makefile # Build system
```

| File | Role |
|------|------|
| `main.c` | Entry point. Reads input (stdin or file), calls `headerParser()` and `bodyParser()`, prints result. |
| `dns.c` | Defines the DNS protocol grammar using Hammer combinators. |
| `dns.h` | Defines `DNSContext` and parser declarations. |
| `bad_packet.bin` | Malformed packet used to verify rejection. |
| `good_packet.bin` | Valid DNS message used for testing. |

`main.c` reads a packet, parses the header, then parses the body using counts stored in `DNSContext`.

---

## Building

```bash
make
```
The Makefile uses pkg-config to find Hammer:
```bash
CC = gcc
CFLAGS = -g $(shell pkg-config --cflags libhammer)
LDFLAGS = $(shell pkg-config --libs libhammer)
TARGET = dns_parser
SRC = main.c

all: $(TARGET)

$(TARGET): $(SRC)
	$(CC) $(CFLAGS) -o $(TARGET) $(SRC) $(LDFLAGS)
```

## Quick Test
Run the parser againt a known-good packet:
```bash
./dns_parser good_packets.bin
```
Expected output:
```bash
Packet Passed
```
Run against a malformed packet:
```bash
./dns_parser bad_packet.bin
```
Expected output:
```bash
Bad Body, Packet Failed
```

---
## Walkthrough Pages

Follow these pages in order for the full tutorial:

| # | Page | Hammer Concepts |
|---|------|-----------------|
| 1 | [Parsing the Header](NTP-Parsing-the-Header) | `h_bits`, `h_attr_bool`, `h_sequence` |
| 2 | [Parsing the body](NTP-Parsing-the-Body) | `h_length_value` `h_choice`, `h_repeat_n`, `h_tell`, `h_action`  |
| 4 | [Assembling the Parser](DNS-Assembling-the-Parser) | Combining header and body parsers |
| 6 | [Running and Testing](DNS-Running-and-Testing) | Testing with good and bad packets |

---

**Next:** [Parsing the Header](DNS-Parsing-the-Header)

**Back to:** [Examples Index](Examples) · [Hammer Fundamentals](Hammer-Fundamentals)