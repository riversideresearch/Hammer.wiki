# Protocol Examples

Each example walks you through building a complete, working parser for a real network protocol using Hammer. The examples are self-contained — each one introduces Hammer concepts as they're needed, with links back to the [Fundamentals](./Hammer-Fundamentals.md) and [Quick Reference](./Hammer-Quick-Reference.md) for deeper explanation.

---

## Available Examples

### [NTP (Network Time Protocol)](./NTP-Overview.md)

| | |
|-|-|
| **Difficulty** | Beginner–Intermediate |
| **Source** | [`ntp.c`](../ntp.c), [`hex.c`](../hex.c), [`main.c`](../main.c) |
| **Packet size** | 48 bytes minimum, variable with extensions |
| **What you'll build** | A validator for NTP packets (RFC 5905) |

**Hammer concepts covered:**

| Concept | Combinator | What NTP Teaches You |
|---------|-----------|----------------------|
| Sub-byte fields | `h_bits` | Parsing 2-bit and 3-bit header fields |
| Value constraints | `h_int_range` | Rejecting invalid version numbers |
| Ordered fields | `h_sequence` | Composing header, timestamps, etc. |
| Alternatives | `h_choice` | Matching different packet types |
| Repetition | `h_many` | Zero or more extension fields |
| Length-prefixed data | `h_put_value`, `h_free_value`, `h_length_value` | Variable-length extension field values |
| Semantic actions | `h_action`, `H_ARULE` | Adjusting lengths, hex-to-byte conversion |
| Parse tree walking | `h_seq_index`, `H_MAKE_*` | Building transformed results |
| End-of-input assertion | `h_end_p`, `h_left` | Ensuring no trailing garbage |

**Pages:**

1. [NTP Overview](./NTP-Overview.md) — Protocol intro, project structure, quick start
2. [Parsing the Header](./NTP-Parsing-the-Header.md) — `h_bits`, `h_int_range`, `h_sequence`
3. [Parsing Data Fields](./NTP-Parsing-Data-Fields.md) — Timestamps, fixed-point numbers
4. [Extension Fields and MAC](./NTP-Extension-Fields-and-MAC.md) — `h_put_value`, `h_length_value`, `h_many`
5. [Assembling the Parser](./NTP-Assembling-the-Parser.md) — `h_choice`, `h_left`, `h_end_p`
6. [Hex Input Preprocessing](./NTP-Hex-Input-Preprocessing.md) — `h_ch_range`, `h_repeat_n`, `H_ARULE`
7. [Running and Testing](./NTP-Running-and-Testing.md) — Build, run, test with real packets

---

## Adding Your Own Example

Have a protocol you'd like to parse with Hammer? See [Adding a New Example](./Adding-a-New-Example.md) for a template and guidelines.

<!-- 
## Future Examples (planned)

### DNS
- TBD

### ICMP  
- TBD
-->
