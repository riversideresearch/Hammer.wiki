DATA packets (opcode 3) carry the actual file contents during a TFTP transfer. Each DATA packet contains a block number and a variable-length payload.

> **Source file:** `tftp.c`  
> **Hammer concepts:** `h_int_range` · `h_many` · `h_end_p` · `h_sequence`

---

## DATA Packet Layout

```
 2 bytes    2 bytes      n bytes
+---------+---------+--------------+
| Opcode  | Block # |    Data      |
+---------+---------+--------------+
```

According to the [RFC](https://www.rfc-editor.org/rfc/rfc1350):

- **Opcode** — 2 bytes, value 3
- **Block #** — 2 bytes, starts at 1 and increments with each packet (range 1–65535)
- **Data** — 0 to 512 bytes of file content

A DATA packet with fewer than 512 bytes of data signals the end of the transfer.

---

## Step 1: Opcode

```c
H_RULE(opc, h_int_range(h_uint16(), 3, 3));
```

This only accepts a value of exactly 3.

---

## Step 2: Block Number

```c
H_RULE(blockNum, h_int_range(h_uint16(), 1, UINT16_MAX));
```

The block number starts at 1, so 0 is invalid. The maximum value is 65535 (`UINT16_MAX`).

---

## Step 3: Data Payload with `h_many` and `h_end_p`

The data field contains zero or more bytes, followed by the end of input:

```c
H_RULE(dataBytes, h_sequence(h_many(h_uint8()), h_end_p(), NULL));
```

`h_many` matches zero or more occurrences of `h_uint8()`, consuming all remaining bytes. `h_end_p()` then asserts there is no unconsumed input.

> **Note:** The RFC specifies that DATA payloads must not exceed 512 bytes. The current parser does not enforce this upper bound — it accepts any payload length. A stricter validator could use `h_repeat_n` or a length-checking `h_attr_bool` to enforce the 512-byte limit.

---

## Step 4: Assemble the DATA Parser

```c
H_RULE(dataPacket, h_sequence(opc, blockNum, dataBytes, NULL));
```

---

## Summary

| Concept | Hammer Function | Why It Matters in TFTP |
|---------|-----------------|------------------------|
| Exact value match | `h_int_range(p, 3, 3)` | Opcode must be exactly 3 |
| Value range | `h_int_range(p, 1, MAX)` | Block number starts at 1 |
| Zero or more | `h_many` | Data payload is variable length |
| End-of-input | `h_end_p` | Ensures all bytes are consumed |

---

**Next:** [ACK Packets](TFTP-ackPacket)

**Previous:** [RRQ/WRQ Packets](TFTP-readWritePacket)
