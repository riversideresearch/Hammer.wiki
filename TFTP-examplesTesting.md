# TFTP parser testing
This page is a subset of the [TFTP wiki](TFTP-Overview).

Here we will introduce and learn to test the TFTP parser.

---

Once you've built the TFTP parser, the next step is to prove it behaves like a strict grammar checker:

- **Good packets** should be accepted (`Packet Passed`)
- **Bad packets** should be rejected (`Packet Failed`)

This project currently tests vs hand typed valid and invalid TFTP packets. Test cases are located in the __main.c__ file.

> **Source files:** `main.c`  
> **Hammer concepts:** (not sure)

---

## Project Structure

```
.
├── Makefile
├── main.c
├── tftp.c
├── README.md
```

The test suite is intentionally split into:

- packets of each message type expected to be accepted
- `packets of each message expected to be rejected
- _in the future_: captured real TFTP packets and test against them

---

## Step 1: Build the Parser

From the project root:

```bash
make
```

This should produce the `tftp` executable in the project root.

---

## Step 2: Run the executable (Manual Testing)

Manual testing is the fastest way to debug one specific failure, and currently the only supported way of providing a test packet

### Run a known-good packet

Expected output:

```
Test 'testnumber' parsed
```

### Run a known-bad packet

Expected output:

```
Test 'testnumber' died
```

---

## Summary

| Task | Command |
|------|---------|
| Build | `make` |
| Run the executable | `run the executable to parse the test packets` |

When everything is correct, all good packets are parsed and all bad packets are rejected — giving you a repeatable regression suite for future parser changes.

---

**Previous:** [Assembling the Full Parser](TFTP-Assembling-the-Parser)  
**Back to:** [Examples Index](Examples)
