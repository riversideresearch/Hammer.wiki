# Getting Started

This page walks you through installing the Hammer parsing combinator library and verifying your setup. Once Hammer is installed, you can dive into any of the [protocol examples](./Examples.md).

---

## Prerequisites

| Tool | Why |
|------|-----|
| **GCC** (or any C compiler) | Compiles parsers written with Hammer |
| **pkg-config** | Locates the Hammer library during build |
| **make** | Most examples use Makefiles |
| **SCons** | Required to build Hammer from source |

---

## Installing Hammer

Hammer must be built from source. It is not available in most system package managers.

### 1. Install SCons

SCons is the build system Hammer uses:

```bash
pip install scons
```

Or use your system package manager (`apt install scons`, `brew install scons`, etc.).

### 2. Clone and build Hammer

```bash
git clone https://github.com/UpstandingHackers/hammer.git
cd hammer
scons
sudo scons install
sudo ldconfig    # refresh the dynamic linker cache (Linux only)
```

### 3. Verify the installation

Hammer installs a pkg-config file. Verify it's found:

```bash
pkg-config --cflags --libs libhammer
```

You should see output like:

```
-I/usr/local/include -L/usr/local/lib -lhammer
```

If this command fails, double-check that `scons install` completed without errors and that `/usr/local/lib/pkgconfig` is in your `PKG_CONFIG_PATH`.

---

## Including Hammer in Your Code

Every C file that uses Hammer needs these headers:

```c
#include <hammer/hammer.h>   // Core API: h_parse, h_uint8, h_sequence, etc.
#include <hammer/glue.h>     // Convenience macros: H_RULE, H_ARULE, H_MAKE_UINT, etc.
```

## Compiling with Hammer

Use `pkg-config` to get the right compiler and linker flags:

```bash
gcc -g $(pkg-config --cflags libhammer) -o my_parser my_parser.c $(pkg-config --libs libhammer)
```

Or in a Makefile:

```makefile
CC = gcc
CFLAGS = -g $(shell pkg-config --cflags libhammer)
LDFLAGS = $(shell pkg-config --libs libhammer)

my_parser: my_parser.c
	$(CC) $(CFLAGS) -o $@ $< $(LDFLAGS)
```

---

## Next Steps

You're ready to learn how Hammer works:

1. **[Hammer Fundamentals](./Hammer-Fundamentals.md)** — Understand the core concepts.
2. **[Protocol Examples](./Examples.md)** — Pick a protocol and build a parser.
