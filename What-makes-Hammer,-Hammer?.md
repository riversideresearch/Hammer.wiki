Hammer is a parser combinator library for building secure parsers in C. It is designed around a simple idea: describe the input language clearly, parse the whole input against that description, and avoid scattered hand-written parsing logic.

Hammer fits especially well when you are parsing binary formats, network packets, or other inputs where ambiguity and partial validation can become security problems.

## Background

Hammer was developed as an open-source parser construction toolkit as part of [DARPA SafeDocs](https://www.darpa.mil/news/2023/safedocs), a program focused on safer handling of complex electronic data formats. SafeDocs emphasized formal grammars, reduced ambiguity, and parser implementations that are easier to inspect and verify.

The same ideas also show up in [LangSec](https://langsec.org/): treat input handling as a formal language recognition problem, not a pile of ad hoc checks spread through application code.

## Design Principles

These principles explain why Hammer is useful for security-focused parsing:

- **Recognize input before processing it.** A parser should completely recognize the input according to a grammar before the program acts on the parsed data.
- **Keep parsing logic simple.** Smaller, clearer parsing machines are easier to reason about and less likely to hide edge-case bugs.
- **Reduce language complexity when possible.** Simpler input formats lead to simpler parsers and fewer ambiguous cases.
- **Avoid hand-rolled parser logic.** Grammar-driven parsers are easier to review than code that probes, guesses, or partially interprets input.
- **Use equivalent parsers at every endpoint.** Systems that consume the same format should agree on what is valid.
- **Make exceptions explicit.** When a format or implementation cannot follow these principles, document the tradeoff clearly.

## Why Use Hammer?

### Parser Combinators

Hammer lets you build larger parsers by composing small parsers. This keeps grammar definitions close to the structure of the format you are trying to recognize.

### Binary and Bit-Level Parsing

Hammer works well for binary protocols because it includes parsers for bytes, integers, and bit fields. This is useful for formats like NTP, DNS, and TFTP, where fields often have exact sizes.

### Multiple Parsing Backends

Hammer includes multiple parsing backends, including Packrat, LL(k), GLR, LALR, and Regex. Different backends can be useful for different grammar shapes without requiring you to rewrite the grammar itself.

### Thread-Safe and Reentrant

Hammer parsers do not rely on shared global parse state. Each parse can run independently, which makes Hammer practical for concurrent programs.

### Portable C

Hammer is written in C and only requires the C99 standard library to build. That keeps it usable in constrained or low-level environments where large runtime dependencies are not practical.

### Readable Grammars

A Hammer grammar is meant to be reviewed. Clear grammar definitions make it easier to understand the accepted input language, explain the threat model, and safely update the parser later.

### Language Bindings

Hammer has bindings for C++, Go, Java, and Python, so the same parser library can be used from several programming environments.

## Next Steps

1. **[Getting Started](Getting-Started)** - Install Hammer and verify your setup.
2. **[Hammer Fundamentals](Hammer-Fundamentals)** - Understand the core concepts.
