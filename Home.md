# Hammer Parsing Library — Tutorial Wiki

Welcome! This wiki teaches you how to use the [Hammer](https://github.com/UpstandingHackers/hammer) parsing combinator library by building real protocol parsers in C. Hammer lets you **declare** what valid binary input looks like and handles the low-level parsing for you.

---

## Learn Hammer

Start here to understand the library itself — these pages are protocol-agnostic.

| Page | What You'll Learn |
|------|-------------------|
| [Getting Started](./Getting-Started.md) | Installing Hammer, verifying your setup |
| [Hammer Fundamentals](./Hammer-Fundamentals.md) | Core concepts — `HParser`, `H_RULE`, data types, `h_parse()`, combinator overview |
| [Hammer Quick Reference](./Hammer-Quick-Reference.md) | Cheat sheet of every Hammer function and macro |

---

## Protocol Examples

Each example walks you through a complete, working parser for a real network protocol. The Hammer concepts are taught in context — you'll see exactly how each combinator is used and why.

| Protocol | Difficulty | Concepts Covered |
|----------|------------|------------------|
| [NTP (Network Time Protocol)](./NTP-Overview.md) | Beginner–Intermediate | `h_bits`, `h_int_range`, `h_sequence`, `h_choice`, `h_many`, `h_put_value`, `h_length_value`, `h_action`, `H_ARULE`, parse tree walking |

> **Want to add a new protocol example?** See [Adding a New Example](./Adding-a-New-Example.md) for guidelines and a template.

---

## How to Use This Wiki

**If you're new to Hammer:**

1. Read [Getting Started](./Getting-Started.md) to install Hammer.
2. Read [Hammer Fundamentals](./Hammer-Fundamentals.md) for the mental model.
3. Pick an example (start with [NTP](./NTP-Overview.md)) and follow it page by page.
4. Keep the [Quick Reference](./Hammer-Quick-Reference.md) open as a companion.

**If you already know Hammer basics:**

Jump straight to an example, or use the [Quick Reference](./Hammer-Quick-Reference.md) to look up specific functions.

---

> **Tip:** Use the [sidebar](./_Sidebar.md) to navigate between pages, or follow the "Next" / "Previous" links at the bottom of each page.
