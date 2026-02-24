Cheat sheet of every Hammer function and macro used in this wiki's examples, organized by category. Links jump to the page where each one is explained.

---

## Macros (from `glue.h`)

### Parser Definition

| Macro | Expands To | Docs |
|-------|------------|------|
| `H_RULE(name, def)` | `HParser *name = def;` | [Hammer Fundamentals](Hammer-Fundamentals#h_rule--naming-your-parsers) |
| `H_ARULE(name, def)` | `HParser *name = h_action(def, act_##name, NULL);` | [NTP: Hex Preprocessing](NTP-Hex-Input-Preprocessing#step-4-semantic-actions-with-h_arule) |
| `H_VRULE(name, def)` | `HParser *name = h_attr_bool(def, validate_##name, NULL);` | [Hammer Fundamentals](Hammer-Fundamentals#custom-validation-with-h_attr_bool) |
| `H_VARULE(name, def)` | Validation *after* action: `h_attr_bool(h_action(def, act_##name, NULL), validate_##name, NULL)` | - |
| `H_AVRULE(name, def)` | Validation *before* action: `h_action(h_attr_bool(def, validate_##name, NULL), act_##name, NULL)` | - |

### Parser Definition with User Data

| Macro | Expands To |
|-------|------------|
| `H_ADRULE(name, def, data)` | `h_action(def, act_##name, data)` |
| `H_VDRULE(name, def, data)` | `h_attr_bool(def, validate_##name, data)` |
| `H_VADRULE(name, def, data)` | Validation *after* action, both receive `data` |
| `H_AVDRULE(name, def, data)` | Validation *before* action, both receive `data` |

### Token Construction (for use inside action functions)

| Macro | Purpose | Docs |
|-------|---------|------|
| `H_MAKE_UINT(val)` | Creates an `HParsedToken` with an unsigned int value | [NTP: Hex Preprocessing](NTP-Hex-Input-Preprocessing#step-5-the-action-function) |
| `H_MAKE_SEQ()` | Creates an empty `HParsedToken` sequence | [NTP: Hex Preprocessing](NTP-Hex-Input-Preprocessing#step-5-the-action-function) |

---

## Data Type Parsers

| Function | Bits | Signed | Example Usage |
|----------|------|--------|---------------|
| `h_bits(n, signed)` | *n* | configurable | [NTP: Header](NTP-Parsing-the-Header#step-1-sub-byte-fields-with-h_bits) - LI (2 bits), VN (3 bits), Mode (3 bits) |
| `h_int8()` | 8 | yes | [NTP: Header](NTP-Parsing-the-Header#step-3-define-each-header-field) - Poll, Precision |
| `h_uint8()` | 8 | no | [NTP: Header](NTP-Parsing-the-Header#step-3-define-each-header-field) - Stratum |
| `h_int16()` | 16 | yes | [NTP: Data Fields](NTP-Parsing-Data-Fields#root-delay-and-root-dispersion-32-bit-fixed-point) - Root Delay/Dispersion halves |
| `h_uint16()` | 16 | no | [NTP: Extensions](NTP-Extension-Fields-and-MAC#step-2-parse-and-store-the-length-with-h_put_value) - Extension length |
| `h_int32()` | 32 | yes | [NTP: Data Fields](NTP-Parsing-Data-Fields#timestamps-64-bit) - Timestamp fractions |
| `h_uint32()` | 32 | no | [NTP: Data Fields](NTP-Parsing-Data-Fields#reference-identifier-32-bit) - Reference ID, Key ID |
| `h_int64()` | 64 | yes | [NTP: Extensions](NTP-Extension-Fields-and-MAC#the-mac-message-authentication-code) - Message Digest |
| `h_uint64()` | 64 | no | - |

---

## Combinators

### Sequencing and Repetition

| Function | Description | Example Usage |
|----------|-------------|---------------|
| `h_sequence(a, b, ..., NULL)` | Parse `a`, `b`, ... in order; result is a `TT_SEQUENCE` | [NTP: Header](NTP-Parsing-the-Header#step-4-combine-fields-with-h_sequence) |
| `h_many(p)` | Parse `p` **zero** or more times; result is a `TT_SEQUENCE` | [NTP: Extensions](NTP-Extension-Fields-and-MAC#repeating-extension-fields-with-h_many) |
| `h_many1(p)` | Parse `p` **one** or more times; result is a `TT_SEQUENCE` | [DNS: Body](DNS-Parsing-the-Body#step-3-defining-a-dns-name) |
| `h_repeat_n(p, n)` | Parse `p` exactly `n` times; result is a `TT_SEQUENCE` | [NTP: Hex Preprocessing](NTP-Hex-Input-Preprocessing#step-2-grouping-hex-pairs-with-h_repeat_n) |
| `h_sepBy(p, sep)` | Zero or more `p` separated by `sep`; results of `sep` are discarded | - |
| `h_sepBy1(p, sep)` | One or more `p` separated by `sep`; results of `sep` are discarded | - |

> **`h_many1` vs `h_sequence` + `h_many`:** `h_many1(p)` and `h_sequence(p, h_many(p), NULL)` match the same inputs, but their results differ. `h_many1` returns a flat sequence, while the `h_sequence` version returns a sequence whose second element is another sequence.

### Choice and Filtering

| Function | Description | Example Usage |
|----------|-------------|---------------|
| `h_choice(a, b, ..., NULL)` | Try parsers in order; return first success | [NTP: Assembling](NTP-Assembling-the-Parser#choosing-between-types-with-h_choice) |
| `h_optional(p)` | Apply `p`; if it fails, succeed with `TT_NONE` instead. Never fails | - |
| `h_int_range(p, lo, hi)` | Parse with `p`; fail if value is outside `[lo, hi]` | [NTP: Header](NTP-Parsing-the-Header#step-2-value-constraints-with-h_int_range) |
| `h_attr_bool(p, pred, data)` | Parse with `p`; fail unless `pred(result, data)` returns true | [Hammer Fundamentals](Hammer-Fundamentals#custom-validation-with-h_attr_bool) |
| `h_butnot(p1, p2)` | Succeed if `p1` matches and `p2` fails, or `p1`'s result is at least as long as `p2`'s | - |
| `h_difference(p1, p2)` | Succeed if `p1` matches and `p2` fails, or `p1`'s result is shorter than `p2`'s | - |
| `h_xor(p1, p2)` | Succeed if **exactly one** of `p1` or `p2` succeeds | - |

### Structural (Discarding Results)

| Function | Description | Example Usage |
|----------|-------------|---------------|
| `h_left(a, b)` | Parse `a` then `b`; return only `a`'s result | [NTP: Assembling](NTP-Assembling-the-Parser#h_left--keep-left-discard-right) |
| `h_right(a, b)` | Parse `a` then `b`; return only `b`'s result | - |
| `h_middle(a, b, c)` | Parse `a`, `b`, `c` in order; return only `b`'s result | - |
| `h_ignore(p)` | Parse with `p`; on success, return a `NULL` AST (elided from surrounding sequences) | - |
| `h_whitespace(p)` | Consume and discard leading whitespace (space, tab, newline, etc.), then apply `p` | - |

### Token and Character Matching

| Function | Description | Example Usage |
|----------|-------------|---------------|
| `h_token(str, len)` | Match the literal byte string `str` of length `len`. Result is `TT_BYTES` | - |
| `h_ch(c)` | Match a single specific byte `c`. Result is `TT_UINT` | - |
| `h_ch_range(lo, hi)` | Match one byte in `[lo, hi]`. Result is `TT_UINT` | [NTP: Hex Preprocessing](NTP-Hex-Input-Preprocessing#step-1-matching-hex-characters-with-h_ch_range) |
| `h_in(charset, len)` | Match one byte if it appears in `charset`. Result is `TT_UINT` | - |
| `h_not_in(charset, len)` | Match one byte if it does **not** appear in `charset`. Result is `TT_UINT` | - |

### Lookahead

| Function | Description |
|----------|-------------|
| `h_and(p)` | Apply `p` without consuming input. Succeeds if `p` succeeds. AST is `NULL` |
| `h_not(p)` | Apply `p` without consuming input. Succeeds if `p` **fails**. AST is `NULL` |
| `h_end_p()` | Assert end of input (zero-width). [NTP: Assembling](NTP-Assembling-the-Parser#defining-the-message-types-with-h_sequence-and-h_end_p) |

### Special

| Function | Description |
|----------|-------------|
| `h_epsilon_p()` | Consume no input, always succeed. Result is non-`NULL` but AST is `NULL` |
| `h_nothing_p()` | Always fail. Useful for stubbing out parsers during development |

### Data-Dependent Parsing

| Function | Description | Example Usage |
|----------|-------------|---------------|
| `h_put_value(p, name)` | Parse with `p`; store result under `name` | [NTP: Extensions](NTP-Extension-Fields-and-MAC#step-2-parse-and-store-the-length-with-h_put_value) |
| `h_free_value(name)` | Retrieve stored value and free the binding | [NTP: Extensions](NTP-Extension-Fields-and-MAC#step-3-retrieve-the-length-with-h_free_value) |
| `h_length_value(len_p, val_p)` | Parse `len_p` for a count *n*, then parse `val_p` *n* times | [NTP: Extensions](NTP-Extension-Fields-and-MAC#step-5-read-variable-length-data-with-h_length_value) |
| `h_action(p, fn, data)` | Parse with `p`; transform result with C function `fn` | [NTP: Extensions](NTP-Extension-Fields-and-MAC#step-4-transform-the-length-with-h_action) |
| `h_indirect()` | Create a forward-declared parser for recursive grammars | [Hammer Fundamentals](Hammer-Fundamentals#indirect-binding-for-recursive-grammars) |
| `h_bind_indirect(indirect, p)` | Bind a parser created with `h_indirect()` to an actual parser `p` | [Hammer Fundamentals](Hammer-Fundamentals#indirect-binding-for-recursive-grammars) |

---

## Runtime API

| Function | Description | Docs |
|----------|-------------|------|
| `h_parse(parser, data, len)` | Run `parser` on `data`; returns `HParseResult *` or `NULL` | [Hammer Fundamentals](Hammer-Fundamentals#running-a-parser-with-h_parse) |
| `h_pprint(stream, tok, indent, delta)` | Pretty-print an `HParsedToken` tree to a `FILE *` stream | [Running and Testing](NTP-Running-and-Testing#debugging-tips) |

---

## Parse Result Types

`HParsedToken` is a discriminated union. The `token_type` field tells you which member of `token_data` is valid. See [Hammer Fundamentals](Hammer-Fundamentals#parse-results-in-detail) for a full explanation.

| `HTokenType` | Value | Union Field | Description |
|--------------|-------|-------------|-------------|
| `TT_NONE` | 1 | - | No value (used by `h_optional` on failure, `h_end_p`, etc.) |
| `TT_BYTES` | 2 | `.bytes` | Byte string with `.token` (pointer) and `.len` (length) |
| `TT_SINT` | 4 | `.sint` | Signed integer (`int64_t`) |
| `TT_UINT` | 8 | `.uint` | Unsigned integer (`uint64_t`) |
| `TT_SEQUENCE` | 16 | `.seq` | Sequence of `HParsedToken *` elements |
| `TT_USER` | 32+ | `.user` | User-defined type (`void *`). See [User-Defined Token Types](Hammer-Fundamentals#user-defined-token-types) |

---

## Parse Tree Manipulation (for Action Functions)

| API | Description | Example Usage |
|-----|-------------|---------------|
| `result->ast` | Root `HParsedToken *` of a parse result | [NTP: Hex Preprocessing](NTP-Hex-Input-Preprocessing#walking-the-parse-tree) |
| `token->token_type` | The `HTokenType` discriminant indicating which union field is valid | [Hammer Fundamentals](Hammer-Fundamentals#parse-results-in-detail) |
| `token->seq->used` | Number of elements in a sequence token | [NTP: Hex Preprocessing](NTP-Hex-Input-Preprocessing#walking-the-parse-tree) |
| `token->uint` | Unsigned integer value of a token | [NTP: Hex Preprocessing](NTP-Hex-Input-Preprocessing#walking-the-parse-tree) |
| `token->sint` | Signed integer value of a token | - |
| `token->bytes.token` | Pointer to byte data in a `TT_BYTES` token | - |
| `token->bytes.len` | Length of byte data in a `TT_BYTES` token | - |
| `h_seq_index(seq, i)` | Get element at index `i` of a sequence | [NTP: Hex Preprocessing](NTP-Hex-Input-Preprocessing#walking-the-parse-tree) |
| `h_seq_snoc(seq, elem)` | Append `elem` to sequence `seq` | [NTP: Hex Preprocessing](NTP-Hex-Input-Preprocessing#walking-the-parse-tree) |
| `H_MAKE_UINT(val)` | Create a new uint token | [NTP: Hex Preprocessing](NTP-Hex-Input-Preprocessing#step-5-the-action-function) |
| `H_MAKE_SEQ()` | Create a new empty sequence token | [NTP: Hex Preprocessing](NTP-Hex-Input-Preprocessing#step-5-the-action-function) |

---

## Built-in Semantic Actions

Hammer provides ready-made action functions you can pass to `h_action` or use with `H_ARULE`. These save you from writing common transformations by hand.

| Function | Description |
|----------|-------------|
| `h_act_first` | Given a sequence, return its **first** element. Asserts the result is a sequence with >= 1 element |
| `h_act_second` | Given a sequence, return its **second** element. Asserts >= 2 elements |
| `h_act_last` | Given a sequence, return its **last** element. Asserts >= 1 element |
| `h_act_index(i, p, data)` | Given a sequence, return element at index `i`. Returns NULL AST if out of bounds |
| `h_act_flatten` | Recursively flatten nested sequences into a single top-level sequence |
| `h_act_ignore` | Replace the AST with `NULL` (action equivalent of the `h_ignore` combinator) |

### Example

```c
H_RULE(pair, h_sequence(h_uint8(), h_uint16(), NULL));

HParser *first_only = h_action(pair, h_act_first, NULL);
HParser *second_only = h_action(pair, h_act_second, NULL);
```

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

### Quoted string (discard delimiters)

```c
H_RULE(quoted, h_middle(h_ch('"'), h_many1(h_ch_range(0x20, 0x7E)), h_ch('"')));
```

### Recursive grammar

```c
HParser *expr = h_indirect();
H_RULE(atom, h_choice(number, expr, NULL));
h_bind_indirect(expr, h_middle(h_ch('('), atom, h_ch(')')));
```

---

**[Back to Home](Home)**
