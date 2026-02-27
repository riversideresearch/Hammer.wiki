Once you've built the TFTP parser, the next step is to verify it correctly accepts valid packets and rejects invalid ones.

- **Good packets** should be accepted (parse succeeds)
- **Bad packets** should be rejected (parse fails)

> **Source file:** `main.c`  
> **Hammer concepts:** `h_parse` failure propagation · structural validation

---

## Project Structure

```
examples/tftp/
├── Makefile       # Build system
├── main.c         # Entry point with test packets
└── tftp.c         # TFTP protocol grammar
```

Test cases are currently defined inline in `main.c` as byte arrays representing valid and invalid TFTP packets.

---

## Step 1: Build the Parser

From the project root:

```bash
make
```

This produces the `tftp` executable.

---

## Step 2: Run the Tests

```bash
./tftp
```

The executable runs each test case and reports the result.

### Expected output for a passing test

```
Test 'testnumber' parsed
```

### Expected output for a failing test

```
Test 'testnumber' died
```

---

## What the Tests Cover

The test suite exercises each packet type with both valid and invalid inputs:

- **RRQ/WRQ** - Valid filenames and modes, invalid opcodes, missing terminators
- **DATA** - Valid block numbers and payloads, invalid opcodes
- **ACK** - Valid block numbers, invalid opcodes
- **ERROR** - Valid error codes and messages, invalid error codes, missing terminators

---

## Summary

| Task | Command |
|------|---------|
| Build | `make` |
| Run tests | `./tftp` |

When everything is correct, all valid packets are accepted and all invalid packets are rejected.

---

**Previous:** [Assembling the Parser](TFTP-Assembling-the-Parser)

**Back to:** [Examples Index](Examples)
