These are the core building blocks of the Hammer library. Everything you build with Hammer uses these primitives, regardless of the protocol.

---

## What Is a Parsing Combinator Library?

A **parsing combinator** library lets you build parsers by *combining* small, reusable parsers into larger ones. Instead of writing procedural code that manually reads bytes and checks values, you **declare** what valid input looks like and Hammer figures out the rest.

Think of it like LEGO:

- You start with tiny bricks: "parse one byte", "parse a 16-bit integer".
- You snap bricks together: "parse this, *then* that" (sequence).
- You add choices: "parse this *or* that" (choice).
- The result is a complete parser assembled from simple, testable pieces.

---

## Including Hammer

Every file that uses Hammer needs these headers:

```c
#include <hammer/hammer.h>   // Core API: h_parse, h_uint8, h_sequence, etc.
#include <hammer/glue.h>     // Convenience macros: H_RULE, H_ARULE, H_MAKE_UINT, etc.
```

[`hammer.h`](https://github.com/riversideresearch/hammer/blob/microhammer/src/hammer.h) provides the combinator functions. [`glue.h`](https://github.com/riversideresearch/hammer/blob/microhammer/src/hammer.h) provides macros that reduce boilerplate.

---

## `HParser` - The Parser Type

Every combinator function returns a pointer to an `HParser`. This is an opaque object that knows how to recognize a specific pattern in a byte stream.

```c
HParser *my_parser = h_uint8();   // A parser that reads one unsigned byte
```

You never look inside an `HParser`. You just compose them and eventually hand one to `h_parse()`.

---

## `H_RULE` - Naming Your Parsers

The `H_RULE` macro is syntactic sugar for declaring an `HParser *` variable:

```c
H_RULE(name, definition);

// expands to:
HParser *name = definition;
```

Using `H_RULE` is the idiomatic way to define parsers in Hammer. It makes your grammar read like a specification:

```c
H_RULE(stratum, h_uint8());
H_RULE(header, h_sequence(leap, version, mode, stratum, poll, precision, NULL));
```

We use `H_RULE` throughout this wiki.

---

## Data Type Parsers

Hammer provides parsers for standard integer types. Each one consumes the appropriate number of bits from the input.

| Parser              | Bits | Signed?      | Notes                                                       |
| ------------------- | ---- | ------------ | ----------------------------------------------------------- |
| `h_bits(n, signed)` | *n*  | configurable | Parse exactly *n* bits. The `signed` parameter is a `bool`. |
| `h_int8()`          | 8    | yes          |                                                             |
| `h_uint8()`         | 8    | no           |                                                             |
| `h_int16()`         | 16   | yes          |                                                             |
| `h_uint16()`        | 16   | no           |                                                             |
| `h_int32()`         | 32   | yes          |                                                             |
| `h_uint32()`        | 32   | no           |                                                             |
| `h_int64()`         | 64   | yes          |                                                             |
| `h_uint64()`        | 64   | no           |                                                             |

### Example

```c
H_RULE(poll, h_int8());            // Parse a signed 8-bit integer
H_RULE(ref_id, h_uint32());        // Parse an unsigned 32-bit integer
H_RULE(leap, h_bits(2, false));    // Parse exactly 2 bits (unsigned)
```

See these in practice in the [NTP Header example](NTP-Parsing-the-Header).

---

## Running a Parser with `h_parse()`

Once you've built a parser, run it with `h_parse()`:

```c
HParseResult *result = h_parse(parser, input_bytes, input_length);
```

| Parameter      | Type              | Description                   |
| -------------- | ----------------- | ----------------------------- |
| `parser`       | `HParser *`       | The parser to run             |
| `input_bytes`  | `const uint8_t *` | Pointer to the raw input data |
| `input_length` | `size_t`          | Number of bytes in the input  |

### Return Value

`h_parse()` returns a pointer to an `HParseResult`, or **`NULL`** if the input didn't match the grammar:

```c
HParseResult *result = h_parse(my_parser, input, input_size);

if (result) {
    printf("Input accepted\n");
} else {
    printf("Input rejected\n");
}
```

The `HParseResult` contains an `ast` field (of type `HParsedToken *`) holding the parsed data tree. We explore this more in the [NTP Hex Preprocessing example](NTP-Hex-Input-Preprocessing).

---

## Key Combinators (Preview)

Here's a preview of the most important combinators. Each one is covered in detail in the [protocol examples](Examples) and the [Quick Reference](Hammer-Quick-Reference).

### Sequencing and Structure

| Combinator                    | Purpose                              | Example Usage                                        |
| ----------------------------- | ------------------------------------ | ---------------------------------------------------- |
| `h_sequence(a, b, ..., NULL)` | Match `a` then `b` then ... in order | [NTP Header](NTP-Parsing-the-Header)                 |
| `h_many(p)`                   | Match `p` zero or more times         | [NTP Extensions](NTP-Extension-Fields-and-MAC)       |
| `h_repeat_n(p, n)`            | Match `p` exactly `n` times          | [NTP Hex Preprocessing](NTP-Hex-Input-Preprocessing) |

### Choice and Filtering

| Combinator                  | Purpose                                      | Example Usage                               |
| --------------------------- | -------------------------------------------- | ------------------------------------------- |
| `h_choice(a, b, ..., NULL)` | Try `a`; if it fails, try `b`; ...           | [NTP Assembling](NTP-Assembling-the-Parser) |
| `h_int_range(p, lo, hi)`    | Match `p` only if its value is in `[lo, hi]` | [NTP Header](NTP-Parsing-the-Header)        |
| `h_left(a, b)`              | Match `a` then `b`, keep only `a`'s result   | [NTP Assembling](NTP-Assembling-the-Parser) |
| `h_end_p()`                 | Assert end of input (consumes nothing)       | [NTP Assembling](NTP-Assembling-the-Parser) |

### Character Matching

| Combinator           | Purpose                           | Example Usage                                        |
| -------------------- | --------------------------------- | ---------------------------------------------------- |
| `h_ch_range(lo, hi)` | Match a single byte in `[lo, hi]` | [NTP Hex Preprocessing](NTP-Hex-Input-Preprocessing) |

### Data-Dependent Parsing

| Combinator                   | Purpose                                                       | Example Usage                                  |
| ---------------------------- | ------------------------------------------------------------- | ---------------------------------------------- |
| `h_put_value(p, name)`       | Parse with `p` and store the result under `name`              | [NTP Extensions](NTP-Extension-Fields-and-MAC) |
| `h_free_value(name)`         | Retrieve a stored value (and free the binding)                | [NTP Extensions](NTP-Extension-Fields-and-MAC) |
| `h_length_value(len, p)`     | Use `len`'s result as a count, then parse `p` that many times | [NTP Extensions](NTP-Extension-Fields-and-MAC) |
| `h_action(p, fn, user_data)` | Parse with `p`, then transform the result with `fn`           | [NTP Extensions](NTP-Extension-Fields-and-MAC) |

---

## The Overall Flow

Every Hammer-based program follows this pattern:

```
1. DEFINE    small parsers for individual fields     (h_uint8, h_bits, ...)
2. COMPOSE   them into larger structures             (h_sequence, h_choice, ...)
3. CONSTRAIN with validation rules                   (h_int_range, h_end_p, ...)
4. RUN       the top-level parser on raw input       (h_parse)
5. CHECK     the result                              (NULL = failure)
```

---

## Next Steps

Pick a protocol example and see these concepts in action:

- **[NTP (Network Time Protocol)](NTP-Overview)** - A complete walkthrough from beginner to intermediate Hammer usage.

Or browse the full list at the **[Examples Index](Examples)**.

---

**Previous:** [Getting Started](Getting-Started)
