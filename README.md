# SOUL Encoding Format Specification

**Version:** 0.1  
**Status:** Draft  
**Date:** 2026-03-10  
**Authors:** Tinnit (soul-ai project)

---

## Abstract

SOUL (Semantic Outline for Understanding Logic) is a machine-native encoding
format for representing source code semantics. It compresses source files into a
sigil-based notation that preserves all semantically relevant information—
structure, contracts, control flow, side effects, and intent—while achieving
90–96% token reduction compared to raw source.

SOUL is designed for consumption by large language models (LLMs). It is not
intended to be human-readable; a separate transcode step may render SOUL back
into human-friendly form.

---

## 1. Design Principles

| # | Principle | Description |
|---|-----------|-------------|
| 1 | **Machine-first** | Every character carries information. No labels, no whitespace padding, no decoration. Human readability is a non-goal. |
| 2 | **Sigil-based** | Single-character sigils define the semantic role of each line. No verbose keywords like `Deps:` or `Exports:`. |
| 3 | **Delimited** | Semicolons (`;`) separate fields within a line. Newlines separate entries. |
| 4 | **Schema-once** | The schema is declared once in the AI system prompt, not repeated per file or per conversation turn. |
| 5 | **Lossless** | All semantically meaningful information is preserved: signatures, control flow, side effects, invariants, intent markers. Implementation details (formatting, variable assignments, boilerplate) are discarded. |
| 6 | **Deterministic** | The same source file always produces the same SOUL encoding. |

---

## 2. Schema Declaration

The following compact schema MUST be provided once in the system prompt. All
SOUL-encoded content assumes the reader has internalized this schema.

```
Code context uses this encoding:
@path;lang;lines[;purpose] >src[;items] +kind sig;line #name=val;line
!invariant;line &guard;fn;line ?branch;fn;line *effect;fn;line ^loop;fn;line
%pattern;conf "todo;line
Import prefix: (none)=external .=internal ~=stdlib
Kind: f=fn m=method s=struct c=class i=interface t=trait e=enum T=type
```

---

## 3. Sigil Reference

### 3.1 `@` — File Header

**Format:** `@path;lang;lines[;purpose]`

Declares a file entry. Every SOUL block begins with exactly one `@` line.

| Field | Required | Description |
|-------|----------|-------------|
| `path` | Yes | File path relative to project root |
| `lang` | Yes | Programming language identifier (`rust`, `typescript`, `python`, etc.) |
| `lines` | Yes | Total line count of the source file |
| `purpose` | No | One-line semantic purpose of the file |

**Example:**
```
@src/parser/compress.rs;rust;312;Semantic compression pipeline
```

### 3.2 `>` — Import / Dependency

**Format:** `>[prefix]source[;item,item,...]`

Declares a dependency. The prefix character encodes the import classification
(see §4).

| Prefix | Classification | Description |
|--------|---------------|-------------|
| *(none)* | External | Third-party crate, package, or module |
| `.` | Internal | Project-local module |
| `~` | Standard library | Language-provided stdlib module |

Items after the semicolon list the specific symbols imported. If omitted, the
entire module is imported.

**Examples:**
```
>serde;Serialize,Deserialize
>.models;User,Post
>~std::collections;HashMap
```

### 3.3 `+` — Export / Public Symbol

**Format:** `+kind signature;line[;doc]`

Declares a public/exported symbol.

| Field | Description |
|-------|-------------|
| `kind` | Abbreviated kind code (see table below) |
| `signature` | Function signature, type definition, etc. |
| `line` | Source line number |
| `doc` | Optional: first line of doc comment (max 120 chars) |

**Kind abbreviations:**

| Code | Meaning |
|------|---------|
| `f` | Function |
| `m` | Method |
| `s` | Struct |
| `c` | Class |
| `i` | Interface |
| `t` | Trait |
| `e` | Enum |
| `T` | Type alias |
| `#` | Constant |

**Examples:**
```
+f compress(file:&SourceFile)->CompressedFile;45;Main compression entry point
+s CompressedFile;12
+t Encoder;8
```

### 3.4 `#` — Constant

**Format:** `#name=value;line`

Declares a named constant. Values exceeding 80 characters are truncated.

**Example:**
```
#MAX_RETRIES=3;7
#DEFAULT_TIMEOUT=30000;8
```

### 3.5 `!` — Invariant

**Format:** `!condition;line`

Declares an assertion, precondition, or invariant that must hold. Common
assertion prefixes (`assert!`, `debug_assert!`) are stripped.

**Example:**
```
!!items.is_empty();42
!count > 0;89
```

### 3.6 `?` — Branch Point

**Format:** `?condition;parent_fn;line`

Declares a conditional branch (`if`, `match`, `switch`, ternary). The
`parent_fn` field identifies the enclosing function.

**Example:**
```
?file.language=="rust";compress;67
?config.mode;process;112
```

### 3.7 `*` — Side Effect

**Format:** `*target;parent_fn;line`

Declares a side-effecting operation: database queries, I/O, network calls,
error handling (`try/catch`), data transformations, and assignments.

**Example:**
```
*db.insert(user);create_user;34
*http.get(url);fetch_data;78
*try/catch;process;90
```

### 3.8 `^` — Loop

**Format:** `^header;parent_fn;line`

Declares a loop construct (`for`, `while`, `loop`, iterator chains).

**Example:**
```
^for file in files;compress_all;23
^while !queue.empty();process;56
```

### 3.9 `&` — Guard / Validation

**Format:** `&condition;parent_fn;line`

Declares a validation check or guard clause, typically leading to early return.

**Example:**
```
&input.is_valid()→!;handle_request;15
&token!=null;authenticate;8
```

### 3.10 `%` — Pattern

**Format:** `%pattern_name;confidence`

Declares a detected architectural or design pattern. Confidence is an integer
percentage (0–100).

**Example:**
```
%CRUD;95
%Middleware;80
%Builder;70
```

### 3.11 `"` — Intent Marker

**Format:** `"text;line`

Captures developer intent signals: `TODO`, `HACK`, `FIXME`, `XXX`. Regular
comments are discarded as noise; only actionable intent markers are preserved.
Text is truncated to 100 characters.

**Example:**
```
"TODO: add rate limiting;156
"FIXME: race condition in cache invalidation;203
```

### 3.12 `=` — Relationship *(Reserved)*

**Format:** `=name;target,target,...`

Declares cross-file relationships for multi-file ("molecule") encoding. Used in
batch mode to express how files connect: data flow, call graphs, shared types.

**Example:**
```
=UserService;UserModel,UserController,Database
```

### 3.13 `$` — Dictionary Reference *(Reserved)*

**Format (header):** `$id=expansion`  
**Format (inline):** `$id` (substituted during decoding)

In batch encoding, frequently repeated strings (paths, type names, module
references) are assigned short numeric IDs. The dictionary header lists all
expansions; subsequent references use `$id` for compression.

**Example:**
```
$0=src/parser
$1=CompressedFile
@$0/encode.rs;rust;180
+f encode(file:&$1)->String;28
```

---

## 4. Import Classification

Imports are classified by a single-character prefix on the source path:

| Prefix | Class | Semantics |
|--------|-------|-----------|
| *(none)* | External | Third-party dependency; version/API stability unknown |
| `.` | Internal | Project-local module; source is available for analysis |
| `~` | Stdlib | Language standard library; assumed stable and documented |

This classification enables LLMs to reason about dependency risk, code
ownership, and whether referenced APIs can be inspected in context.

---

## 5. Semantic Layers

SOUL organizes code semantics into five layers, each captured by specific
sigils:

### Layer 1: Structure

**Sigils:** `@`, `>`, `+`, `#`

The skeleton of a file: what it is, what it depends on, what it exports, and
what constants it defines. Sufficient for understanding API surface and
dependency graph.

### Layer 2: Contracts

**Sigils:** `!`, `&`

Pre/postconditions, assertions, invariants, and guard clauses. Defines what
the code *guarantees* and what it *requires*.

### Layer 3: Relationships

**Sigils:** `=`, `$`

Cross-file connections and shared references. Enables understanding of a
codebase as a system rather than isolated files.

### Layer 4: Logic

**Sigils:** `?`, `*`, `^`

Control flow, side effects, and iteration. Captures *what the code does*
without reproducing *how it does it*.

### Layer 5: Intent

**Sigils:** `%`, `"`

High-level patterns and developer annotations. Captures *why the code exists*
and *what problems remain*.

---

## 6. Pattern Detection

SOUL identifies recurring architectural patterns and emits them as `%` lines
with confidence scores. Currently recognized patterns:

| Pattern | Description |
|---------|-------------|
| **CRUD** | Create/Read/Update/Delete operations on a data entity |
| **Middleware** | Request/response pipeline processing |
| **Event-Driven** | Publish/subscribe or event handler architecture |
| **Builder** | Incremental object construction with chained methods |
| **API Routes** | HTTP endpoint definitions and route handlers |

Pattern detection is heuristic. Confidence scores reflect the strength of
signal found in the source (e.g., presence of all four CRUD operations yields
higher confidence than two).

---

## 7. Batch Encoding

When encoding multiple files, SOUL applies two additional passes:

1. **Dictionary compression** (`$`): Identify strings appearing in 2+ files,
   assign short IDs, emit a dictionary header, and replace occurrences.

2. **Relationship detection** (`=`): Analyze cross-file references (shared
   types, function calls, module imports) and emit a relationship map.

The batch output format is:

```
$0=repeated_string_0
$1=repeated_string_1
...
@file1;lang;lines
...
@file2;lang;lines
...
=entity;connection,connection
```

---

## 8. Results

Measured compression on the soul-ai codebase itself:

| File | Source Tokens | SOUL Tokens | Reduction |
|------|-------------|-------------|-----------|
| `src/parser/compress.rs` | 8,957 | 927 | **89.7%** |
| `src/main.rs` | 750 | 30 | **96.0%** |

Token counts measured with `cl100k_base` (GPT-4/Claude tokenizer). Compression
ratio improves with file size and boilerplate density.

---

## 9. Future Work

### 9.1 Dictionary Compression (`$`)

Expand dictionary to cover not just repeated strings but common type patterns,
signature templates, and path prefixes. Investigate optimal dictionary size
vs. overhead tradeoff.

### 9.2 Relationship Maps (`=`)

Richer relationship semantics: data flow direction, call frequency hints,
ownership vs. reference, inheritance/implementation chains.

### 9.3 Binary Encoding

A binary wire format for SOUL, replacing UTF-8 sigils with byte-level opcodes.
Target: further 40–60% size reduction for storage and transmission, with
instant decode to text SOUL for LLM consumption.

### 9.4 Incremental Encoding

Delta-encoded updates: given a previous SOUL snapshot and a diff, emit only
changed entries. Enables efficient streaming of codebase changes.

### 9.5 Multi-Language Normalization

Unify language-specific constructs into common semantic primitives (e.g.,
Rust `impl` blocks and TypeScript `class` methods both emit `+m`).

---

## Appendix A: Complete Encoding Example

**Source (Rust):**
```rust
use std::collections::HashMap;
use serde::Serialize;
use crate::models::User;

const MAX_USERS: usize = 1000;

/// Create a new user in the database
pub fn create_user(name: &str, email: &str) -> Result<User, Error> {
    assert!(!name.is_empty());
    if email.contains('@') {
        let user = User::new(name, email);
        db::insert(&user)?;
        Ok(user)
    } else {
        Err(Error::InvalidEmail)
    }
}
```

**SOUL encoding:**
```
@src/service.rs;rust;17;User creation service
>~std::collections;HashMap
>serde;Serialize
>.models;User
#MAX_USERS=1000;5
+f create_user(name:&str,email:&str)->Result<User,Error>;8;Create a new user in the database
!!name.is_empty();9
?email.contains('@');create_user;10
*db::insert(&user);create_user;12
%CRUD;60
```

---

## Appendix B: Grammar (Informative)

```
soul       = entry*
entry      = (header | import | export | constant | invariant
             | branch | effect | loop | guard | pattern
             | intent | relationship | dictentry) NEWLINE
header     = "@" path ";" lang ";" lines (";" purpose)?
import     = ">" prefix? source (";" items)?
export     = "+" kind " " signature ";" line (";" doc)?
constant   = "#" name "=" value ";" line
invariant  = "!" condition ";" line
branch     = "?" condition ";" parent ";" line
effect     = "*" target ";" parent ";" line
loop       = "^" header ";" parent ";" line
guard      = "&" condition ";" parent ";" line
pattern    = "%" name ";" confidence
intent     = '"' text ";" line
relationship = "=" name ";" targets
dictentry  = "$" id "=" expansion

prefix     = "." | "~"
items      = item ("," item)*
targets    = target ("," target)*
kind       = "f" | "m" | "s" | "c" | "i" | "t" | "e" | "T" | "#"
confidence = INTEGER          ; 0-100
line       = INTEGER          ; 1-indexed source line number
```

---

*End of specification.*
