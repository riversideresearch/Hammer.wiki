This wiki teaches you how to use the [Hammer](https://github.com/riversideresearch/hammer) parsing combinator library by building real protocol parsers in C. Hammer lets you **declare** what valid binary input looks like and handles the low-level parsing for you.

---

## Recommended Reading Order

If you're new to Hammer, go through these in order:

1. [Getting Started](Getting-Started) - Install Hammer and verify your setup.
2. [Hammer Fundamentals](Hammer-Fundamentals) - Core concepts: `HParser`, `H_RULE`, data types, combinators.
3. Pick an example (start with [NTP](NTP-Overview)) and follow it page by page.
4. Keep the [Quick Reference](Hammer-Quick-Reference) open as a companion.

If you already know the basics, jump straight to an example or use the [Quick Reference](Hammer-Quick-Reference) to look up specific functions. For testing and extending Hammer, see [Unit Testing](Unit-Testing) and [Extending Hammer](Extending-Hammer).

---

## Protocol Examples

Each example walks through a complete, working parser for a real network protocol.

| Protocol | Difficulty | Status |
|----------|------------|--------|
| [NTP (Network Time Protocol)](NTP-Overview) | Beginner | Complete |
| [DNS (Domain Name System)](DNS-Overview) | Intermediate | Coming Soon |
| [TFTP (Trivial File Transfer Protocol)](TFTP-Overview) | Beginner | Coming Soon |

> **Want to add a new protocol example?** See [Adding a New Example](Adding-a-New-Example).

---

> **Tip:** Use the sidebar to navigate between pages, or follow the "Next" / "Previous" links at the bottom of each page.
