# NTP: Running and Testing

This page covers how to build, run, and test the NTP parser with both real captured packets and hand-crafted test inputs.

---

## Building

```bash
make
```

This produces the `ntp_parser` executable. See [Getting Started](./Getting-Started.md) for prerequisites.

To clean and rebuild:

```bash
make clean && make
```

---

## Input Modes

The parser accepts **raw bytes** (not hex strings). There are two ways to provide input:

### 1. File Input

Pass a file path as a command-line argument:

```bash
./ntp_parser packet/ntp_stream.bin
```

### 2. Standard Input (stdin)

Pipe raw bytes through stdin:

```bash
cat packet/ntp_stream.bin | ./ntp_parser
```

### Converting Hex Strings to Raw Bytes

If you have a hex string (common when working with protocol specs or packet captures), convert it to raw bytes with `xxd`:

```bash
echo -n "e30003fa000100000001000000000000000000000000000000000000000000000000000000000000ec17ee223f54e6a6" | xxd -r -p | ./ntp_parser
```

The flags:
- `echo -n` — no trailing newline
- `xxd -r -p` — reverse hex dump, plain (no line numbers)

---

## Quick Test with the Included Packet

The Makefile includes a convenience target that runs the parser against a real captured NTP packet:

```bash
make testp
```

This runs:

```bash
cat packet/ntp_stream.bin | ./ntp_parser
```

Expected output:

```
Reading from stdin
Packet accepted
```

---

## Test Cases

### Minimal Valid Packet (48 bytes — essential fields only)

The smallest valid NTP packet is exactly 48 bytes: header + data fields, no extensions, no MAC.

```bash
echo -n "e30003fa000100000001000000000000000000000000000000000000000000000000000000000000ec17ee223f54e6a6" \
  | xxd -r -p | ./ntp_parser
```

**Breakdown:**

| Hex | Field | Value |
|-----|-------|-------|
| `e3` | LI=3, VN=4, Mode=3 | Header byte 1 |
| `00` | Stratum | 0 |
| `03` | Poll | 3 |
| `fa` | Precision | -6 (signed) |
| `00010000` | Root Delay | 0x0001, 0x0000 |
| `00010000` | Root Dispersion | 0x0001, 0x0000 |
| `00000000` | Reference ID | 0 |
| `0000000000000000` | Reference Timestamp | 0 |
| `0000000000000000` | Origin Timestamp | 0 |
| `0000000000000000` | Receive Timestamp | 0 |
| `ec17ee223f54e6a6` | Transmit Timestamp | non-zero |

Expected: **`Packet accepted`**

### Invalid Packet (bad version number)

Change the first byte so the version number is out of range (1–4):

```bash
# First byte 0x03: LI=0, VN=0, Mode=3 — VN=0 is invalid (must be 1-4)
echo -n "030003fa000100000001000000000000000000000000000000000000000000000000000000000000ec17ee223f54e6a6" \
  | xxd -r -p | ./ntp_parser
```

Expected: **`Packet rejected`** (version 0 is outside the valid range 1–4)

### Packet With Trailing Garbage

Add extra bytes after a valid 48-byte packet:

```bash
echo -n "e30003fa000100000001000000000000000000000000000000000000000000000000000000000000ec17ee223f54e6a6DEADBEEF" \
  | xxd -r -p | ./ntp_parser
```

Expected: **`Packet rejected`** — the `h_end_p()` combinator detects unconsumed bytes.

### Truncated Packet

Send fewer than 48 bytes:

```bash
echo -n "e30003fa00010000" | xxd -r -p | ./ntp_parser
```

Expected: **`Packet rejected`** — not enough data for the mandatory fields.

---

## Capturing Your Own NTP Packets

If you want to test with real network traffic, follow the steps in [`packet/steps.md`](../packet/steps.md):

### 1. Capture an NTP packet

```bash
sudo tcpdump -i enp2s1 -c 1 port 123 -s 0 -w ntp_packet.pcap
```

> Replace `enp2s1` with your network interface (use `ip link` to find it). Port 123 is the standard NTP port.

### 2. Extract the UDP payload

```bash
tshark -r ntp_packet.pcap -T fields -e udp.payload > ntp_stream.hex
```

### 3. Convert hex to binary

```bash
xxd -r -p ntp_stream.hex > ntp_stream.bin
```

### 4. Run the parser

```bash
./ntp_parser ntp_stream.bin
```

---

## Understanding Parser Output

The parser currently outputs one of two messages:

| Output | Meaning |
|--------|---------|
| `Packet accepted` | The input matched the NTP grammar (exit code 0) |
| `Packet rejected` | The input did not match (exit code -1) |

You can use the exit code in scripts:

```bash
./ntp_parser packet/ntp_stream.bin && echo "Valid NTP" || echo "Not valid NTP"
```

---

## Debugging Tips

1. **Check byte count:** An NTP packet must be at least 48 bytes. Count your hex characters — you need at least 96 hex chars (2 per byte).

2. **Check the first byte:** Decode it manually to verify LI, VN, and Mode are in range:
   ```
   Byte: 0xE3 = 11100011 binary
   LI   = 11 (binary) = 3  ✓ (0-3)
   VN   = 100 (binary) = 4 ✓ (1-4)
   Mode = 011 (binary) = 3 ✓ (0-7)
   ```

3. **Use `xxd` to inspect binary files:**
   ```bash
   xxd packet/ntp_stream.bin | head
   ```

4. **Use `h_pprint` for debugging:** During development, you can temporarily add `h_pprint(stdout, result->ast, 0, 4);` after a successful parse to dump the entire parse tree. This is invaluable for verifying that fields were split correctly.

---

**Back to:** [NTP Overview](./NTP-Overview.md) · [Examples Index](./Examples.md)

**Previous:** [Hex Input Preprocessing](./NTP-Hex-Input-Preprocessing.md)
