# Hammer Quick Reference

A cheat sheet of every Hammer function and macro used in this wiki's examples, organized by category. Click the links to jump to the page where each one is explained in detail.

---

## Macros (from `glue.h`)

| Macro | Expands To | Docs |
|-------|------------|------|
| `H_RULE(name, def)` | `HParser *name = def;` | [Hammer Fundamentals](./Hammer-Fundamentals.md#h_rule--naming-your-parsers) |
| `H_ARULE(name, def)` | `HParser *name = h_action(def, act_##name, NULL);` | [NTP: Hex Preprocessing](./NTP-Hex-Input-Preprocessing.md#step-4-semantic-actions-with-h_arule) |
| `H_MAKE_UINT(val)` | Creates an `HParsedToken` with an unsigned int value | [NTP: Hex Preprocessing](./NTP-Hex-Input-Preprocessing.md#step-5-the-action-function) |
| `H_MAKE_SEQ()` | Creates an empty `HParsedToken` sequence | [NTP: Hex Preprocessing](./NTP-Hex-Input-Preprocessing.md#step-5-the-action-function) |

---

## Data Type Parsers

| Function | Bits | Signed | Example Usage |
|----------|------|--------|---------------|
| `h_bits(n, signed)` | *n* | configurable | [NTP: Header](./NTP-Parsing-the-Header.md#step-1-sub-byte-fields-with-h_bits) — LI (2 bits), VN (3 bits), Mode (3 bits) |
| `h_int8()` | 8 | yes | [NTP: Header](./NTP-Parsing-the-Header.md#step-3-define-each-header-field) — Poll, Precision |
| `h_uint8()` | 8 | no | [NTP: Header](./NTP-Parsing-the-Header.md#step-3-define-each-header-field) — Stratum |
| `h_int16()` | 16 | yes | [NTP: Data Fields](./NTP-Parsing-Data-Fields.md#root-delay-and-root-dispersion-32-bit-fixed-point) — Root Delay/Dispersion halves |
| `h_uint16()` | 16 | no | [NTP: Extensions](./NTP-Extension-Fields-and-MAC.md#step-2-parse-and-store-the-length-with-h_put_value) — Extension length |
| `h_int32()` | 32 | yes | [NTP: Data Fields](./NTP-Parsing-Data-Fields.md#timestamps-64-bit) — Timestamp fractions |
| `h_uint32()` | 32 | no | [NTP: Data Fields](./NTP-Parsing-Data-Fields.md#reference-identifier-32-bit) — Reference ID, Key ID |
| `h_int64()` | 64 | yes | [NTP: Extensions](./NTP-Extension-Fields-and-MAC.md#the-mac-message-authentication-code) — Message Digest |
| `h_uint64()` | 64 | no | — |

---

## Combinators

### Sequencing and Repetition

| Function | Description | Example Usage |
|----------|-------------|---------------|
| `h_sequence(a, b, ..., NULL)` | Parse `a`, `b`, ... in order; result is a sequence | [NTP: Header](./NTP-Parsing-the-Header.md#step-4-combine-fields-with-h_sequence) |
| `h_many(p)` | Parse `p` zero or more times | [NTP: Extensions](./NTP-Extension-Fields-and-MAC.md#repeating-extension-fields-with-h_many) |
| `h_repeat_n(p, n)` | Parse `p` exactly `n` times | [NTP: Hex Preprocessing](./NTP-Hex-Input-Preprocessing.md#step-2-grouping-hex-pairs-with-h_repeat_n) |

### Choice and Filtering

| Function | Description | Example Usage |
|----------|-------------|---------------|
| `h_choice(a, b, ..., NULL)` | Try parsers in order; return first success | [NTP: Assembling](./NTP-Assembling-the-Parser.md#choosing-between-types-with-h_choice) |
| `h_int_range(p, lo, hi)` | Parse with `p`; fail if value is outside `[lo, hi]` | [NTP: Header](./NTP-Parsing-the-Header.md#step-2-value-constraints-with-h_int_range) |
| `h_left(a, b)` | Parse `a` then `b`; return only `a`'s result | [NTP: Assembling](./NTP-Assembling-the-Parser.md#h_left--keep-left-discard-right) |
| `h_end_p()` | Assert end of input (zero-width) | [NTP: Assembling](./NTP-Assembling-the-Parser.md#defining-the-message-types-with-h_sequence-and-h_end_p) |

### Character Matching

| Function | Description | Example Usage |
|----------|-------------|---------------|
| `h_ch_range(lo, hi)` | Match one byte in `[lo, hi]` | [NTP: Hex Preprocessing](./NTP-Hex-Input-Preprocessing.md#step-1-matching-hex-characters-with-h_ch_range) |

### Data-Dependent Parsing

| Function | Description | Example Usage |
|----------|-------------|---------------|
| `h_put_value(p, name)` | Parse with `p`; store result under `name` | [NTP: Extensions](./NTP-Extension-Fields-and-MAC.md#step-2-parse-and-store-the-length-with-h_put_value) |
| `h_free_value(name)` | Retrieve stored value and free the binding | [NTP: Extensions](./NTP-Extension-Fields-and-MAC.md#step-3-retrieve-the-length-with-h_free_value) |
| `h_length_value(len_p, val_p)` | Parse `len_p` for a count *n*, then parse `val_p` *n* times | [NTP: Extensions](./NTP-Extension-Fields-and-MAC.md#step-5-read-variable-length-data-with-h_length_value) |
| `h_action(p, fn, data)` | Parse with `p`; transform result with C function `fn` | [NTP: Extensions](./NTP-Extension-Fields-and-MAC.md#step-4-transform-the-length-with-h_action) |

---

## Runtime API

| Function | Description | Docs |
|----------|-------------|------|
| `h_parse(parser, data, len)` | Run `parser` on `data`; returns `HParseResult *` or `NULL` | [Hammer Fundamentals](./Hammer-Fundamentals.md#running-a-parser-with-h_parse) |

---

## Parse Tree Manipulation (for Action Functions)

| API | Description | Example Usage |
|-----|-------------|---------------|
| `result->ast` | Root `HParsedToken *` of a parse result | [NTP: Hex Preprocessing](./NTP-Hex-Input-Preprocessing.md#walking-the-parse-tree) |
| `token->seq->used` | Number of elements in a sequence token | [NTP: Hex Preprocessing](./NTP-Hex-Input-Preprocessing.md#walking-the-parse-tree) |
| `token->uint` | Unsigned integer value of a token | [NTP: Hex Preprocessing](./NTP-Hex-Input-Preprocessing.md#walking-the-parse-tree) |
| `h_seq_index(seq, i)` | Get element at index `i` of a sequence | [NTP: Hex Preprocessing](./NTP-Hex-Input-Preprocessing.md#walking-the-parse-tree) |
| `h_seq_snoc(seq, elem)` | Append `elem` to sequence `seq` | [NTP: Hex Preprocessing](./NTP-Hex-Input-Preprocessing.md#walking-the-parse-tree) |
| `H_MAKE_UINT(val)` | Create a new uint token | [NTP: Hex Preprocessing](./NTP-Hex-Input-Preprocessing.md#step-5-the-action-function) |
| `H_MAKE_SEQ()` | Create a new empty sequence token | [NTP: Hex Preprocessing](./NTP-Hex-Input-Preprocessing.md#step-5-the-action-function) |

---

## Common Patterns

### Fixed-size field

```c
H_RULE(my_field, h_uint32());
```

### Sub-byte field with validation

```c
H_RULE(my_field, h_int_range(h_bits(3, false), 0, 7));
```

### Fixed-point number (split into halves)

```c
H_RULE(my_field, h_sequence(h_int16(), h_int16(), NULL));
```

### Length-prefixed variable data

```c
HParsedToken *adjust_len(const HParseResult *p, void *user_data) {
    return H_MAKE_UINT(p->ast->uint - HEADER_SIZE);
}

H_RULE(my_field,
       h_sequence(
           h_put_value(h_uint16(), "len"),
           h_length_value(h_action(h_free_value("len"), adjust_len, NULL), h_uint8()),
           NULL));
```

### Zero-or-more repetition

```c
H_RULE(many_fields, h_many(single_field));
```

### Ordered alternatives with end-of-input

```c
H_RULE(type_a, h_sequence(fields_a, h_end_p(), NULL));
H_RULE(type_b, h_sequence(fields_b, h_end_p(), NULL));
HParser *parser = h_left(h_choice(type_a, type_b, NULL), h_end_p());
```

---

**[Back to Home](./Home.md)**
