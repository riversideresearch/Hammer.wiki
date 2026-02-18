# Adding a New Example

Want to add a parser for another protocol? This page provides a template and guidelines to keep examples consistent across the wiki.

---

## What Makes a Good Example

A good Hammer tutorial example should:

- **Parse a real protocol** — Readers learn better from practical, recognizable formats.
- **Introduce new concepts** — Or demonstrate familiar concepts in a different context.
- **Be self-contained** — A reader should be able to follow the example without reading other examples first (though linking to [Hammer Fundamentals](./Hammer-Fundamentals.md) is encouraged).
- **Include test data** — Provide sample packets or inputs so readers can run the parser immediately.

---

## Suggested Structure

Each protocol example should have at minimum:

| Page | Purpose |
|------|---------|
| `<Protocol>-Overview.md` | Protocol intro, packet format diagram, project structure, build instructions, page index |
| `<Protocol>-<Topic>.md` (one or more) | Walkthrough pages that build the parser step by step |
| `<Protocol>-Running-and-Testing.md` | How to build, run, and test with sample data |

### Naming Convention

Prefix all pages for your protocol with the protocol name:

```
NTP-Overview.md
NTP-Parsing-the-Header.md
NTP-Running-and-Testing.md

DNS-Overview.md
DNS-Parsing-the-Header.md
DNS-Running-and-Testing.md
```

This keeps pages grouped when sorted alphabetically and avoids name collisions.

---

## Page Template

Use this template for your Overview page:

```markdown
# Example: <Protocol Name>

Brief description of the protocol and what the parser does.

> **Prerequisites:** [Getting Started](./Getting-Started.md) — Hammer installed.

---

## The Protocol

ASCII diagram of the packet format (use RFC-style diagrams).

### Why This Is a Good Hammer Example

Bullet list of which Hammer features this protocol exercises.

---

## Project Structure

File listing with roles.

## Building

Build commands.

## Quick Smoke Test

Command + expected output.

---

## Walkthrough Pages

| # | Page | Hammer Concepts |
|---|------|-----------------|
| 1 | [Page Title](./Link.md) | Concepts covered |
| ... | ... | ... |

---

**Next:** [First walkthrough page](./Link.md)

**Back to:** [Examples Index](./Examples.md)
```

---

## Walkthrough Page Guidelines

Each walkthrough page should:

1. **Start with the protocol context** — Show the relevant part of the packet format.
2. **Introduce the Hammer concepts needed** — Explain each combinator with a parameter table.
3. **Show the actual code** — Use code blocks from the source files.
4. **Include a worked example** — Trace through sample input bytes to show what happens.
5. **End with a summary table** — Quick recap of concepts → combinators → when to use.
6. **Link to the next page** — Use Previous/Next navigation at the bottom.

### Cross-Linking

- Link to [Hammer Fundamentals](./Hammer-Fundamentals.md) when explaining concepts that are covered there.
- Link to the [Quick Reference](./Hammer-Quick-Reference.md) for function signatures.
- Link to other examples when the same combinator is used differently.

---

## Updating the Wiki

After creating your example pages:

1. **Add an entry to [Examples.md](./Examples.md)** — Include protocol name, difficulty, and concepts covered.
2. **Update [_Sidebar.md](./_Sidebar.md)** — Add your protocol under the "Protocol Examples" section.
3. **Update [Hammer Quick Reference](./Hammer-Quick-Reference.md)** — Add "Used In" links for any new combinator usages.

---

**Back to:** [Examples Index](./Examples.md) · [Home](./Home.md)
