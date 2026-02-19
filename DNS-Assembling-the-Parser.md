# Assembling the Full Parser

In the DNS example, “assembling the parser” is less about building one giant `HParser *` and more about wiring together:

1. A **shared context** (`DNSContext`) that holds header-derived information
2. A **header parse** that fills that context
3. A **body parse** that uses the stored values to validate the rest of the message

This page walks through how `main.c` and `dns.h` work together to do that.

> **Source files:** `main.c`, `dns.h`  
> **Hammer concepts:** `h_parse` · context-driven parsing · failure propagation

---

## The Glue: `DNSContext` (dns.h)

DNS is a header-driven protocol. The header tells you how many Questions/Answers/etc. you must parse. To support that, the parser uses a small context struct shared between header and body parsing:

```c
typedef struct {
    uint16_t qdcount;
    uint16_t ancount;
    uint16_t nscount;
    uint16_t arcount;
    uint16_t packet_len;
    uint16_t curr_storage;
} DNSContext;
```

### What each field is used for

| Field | Set By | Used By | Meaning |
|------|--------|---------|---------|
| `qdcount` | header parser (`h_action`) | body parser (`h_repeat_n`) | number of Question entries |
| `ancount` | header parser (`h_action`) | body parser (`h_repeat_n`) | number of Answer RRs |
| `nscount` | header parser (`h_action`) | body parser (`h_repeat_n`) | number of Authority RRs |
| `arcount` | header parser (`h_action`) | body parser (`h_repeat_n`) | number of Additional RRs |
| `packet_len` | `main.c` | pointer validation | total message length in bytes |
| `curr_storage` | body parser (`h_tell` + `h_action`) | pointer validation | “current position” used to validate compression pointers |

> **Key idea:** the header parser doesn’t just “recognize bytes” - it also *initializes state* the body parser depends on.

---

## Step 1: Read Input and Initialize Context (main.c)

`main.c` reads up to 1024 bytes from either stdin or a file:

```c
size_t input_size = fread(input, 1, sizeof(input), f_input);
```

Then it initializes the context:

```c
DNSContext ctx = {0};
ctx.packet_len = input_size;
```

This ensures:

- All count fields begin at 0
- `packet_len` is available for bounds checks (especially pointer offset validation)

---

## Step 2: Parse the Header First

The header must be parsed first because it determines the shape of the body.

```c
HParser *header = headerParser(&ctx);
HParseResult *header_result = h_parse(header, input, input_size);
```

If the header parse fails, the program rejects the packet immediately:

```c
if (!header_result) {
    puts("Bad header, Packet Failed");
    h_parse_result_free(header_result);
    return 1;
}
```

### What “success” means here

If `header_result` is non-NULL, the header parser has:

- Consumed a valid 12-byte DNS header
- Validated required invariants (e.g., Z bits are zero)
- Stored `qdcount/ancount/nscount/arcount` into `ctx` using `h_action`

At this point, the body parser can run deterministically.

---

## Step 3: Guard Against Too-Short Input

Before parsing the body, `main.c` checks that the packet is at least 12 bytes:

```c
if (input_size < 12) {
    puts("Bad body, Packet Failed");
    h_parse_result_free(header_result);
    return 1;
}
```

Even though a header parse would normally fail if fewer than 12 bytes exist, this check makes the body slice logic safe and explicit.

---

## Step 4: Parse the Body Using the Stored Counts

The body parser is run against the bytes *after* the header:

```c
HParser *body = bodyParser(&ctx);
HParseResult *body_result = h_parse(body, input + 12, input_size - 12);
```

This is where the context fields set by the header matter:

- `ctx.qdcount` controls how many Questions must parse
- `ctx.ancount`, `ctx.nscount`, `ctx.arcount` control how many RRs parse in each section
- `ctx.packet_len` and `ctx.curr_storage` support pointer validation

If body parsing fails, the packet is rejected:

```c
if (!body_result) {
    puts("Bad body, Packet Failed");
    h_parse_result_free(header_result);
    h_parse_result_free(body_result);
    return 1;
}
```

---

## Step 5: Final Verdict and Cleanup

If both parses succeed, the packet is accepted:

```c
if (header_result && body_result) {
    puts("Packet Passed");
    h_parse_result_free(header_result);
    h_parse_result_free(body_result);
    return 0;
}
```

Otherwise, it fails (with cleanup in both paths).

### Why free parse results?

Hammer allocates structures for parse results. Even if you don’t use the AST, you should free the results to avoid leaks:

- `h_parse_result_free(header_result)`
- `h_parse_result_free(body_result)`

---

## Important Note: Pointer Offsets vs Parsing `input + 12`

DNS compression pointer offsets are defined relative to the **start of the DNS message** (byte 0).

In this example, the body parser is run on a sliced buffer (`input + 12`). That means any “current position” computed inside the body parser is naturally relative to the *body slice*, not the original message.

There are two common ways to handle this correctly:

1. **Adjust positions in context** by adding a base offset (12) when storing `curr_storage`
2. **Parse the entire message with a single top-level parser** (`Header` + `Body`) so offsets stay in one coordinate system

If you keep the current two-parse approach, make sure your pointer validation logic accounts for the 12-byte header offset when comparing `h_tell()` positions against pointer targets.

---

## Summary

What makes this assembly pattern work is the shared context:

- The **header** parse validates the fixed structure and populates `DNSContext`
- The **body** parse uses that stored information to validate variable-length sections
- The program accepts a packet only if both parses succeed

This is a clean, practical approach for a *validator*:

- It rejects invalid packets early
- It keeps header and body logic modular
- It uses the DNS spec’s “counts drive structure” rule directly in the grammar

---

**Next:** [Running and Testing](DNS-Running-and-Testing)  
**Previous:** [Parsing the Body](DNS-Parsing-the-Body)
