# meme-transpiler

A target-code generator written entirely in **Memelang** (100% pure Memelang) that parses and type-checks a `.meme` source program using the vendored parser and checker modules, and transpiles the typed AST to Python 3 source code.

This project implements **Self-Hosting Step 10** of the Memelang compiler ladder.

---

## 1. CLI Usage

The transpiler provides a thin CLI argument router implemented in [main.meme](file:///mnt/ssd/projects/meme-transpiler/main.meme):

### Transpile to Python 3
```bash
./transpiler_bin transpile <file.meme> -o <out.py>
```
* Compiles `<file.meme>`, validates static types using `checker.meme`, and emits self-contained Python 3 code to `<out.py>`.
* If `<out.py>` is `-`, the transpiled Python code is written to standard output.
* If any type errors or unsupported constructs are detected, compilation is aborted with exit code 1.

### Static Verification / Type Checking
```bash
./transpiler_bin check <file.meme> [more.meme ...]
```
* Runs static verification on the specified `.meme` files using the checker without code generation.

---

## 2. Transpilation Subset

The transpiler covers the core grammar and the parser's typed AST nodes:

### Statements
* **Record Definitions**: Dataclasses decorated with `@_dataclass(unsafe_hash=True, order=True)` with default field initializers and JSON deserializer/serializer helpers.
* **Function Definitions**: `function name(params) -> ReturnType:` transpiled to standard Python `def name(params):`.
* **Variable Declarations & Assignments**: `define [list|set|map] name as expr` and `set target to expr`.
* **Control Flow**:
  * `if / else if / else`
  * `while <cond>:`
  * `for each <var> in <collection>:` (with slice-copy for lists and deterministic sorted key iteration for maps and sets)
  * `for <var> from <start> to <end>:`
  * `return <expr>`
  * `exit with code <code>`
* **I/O Statements**:
  * `print`: Exact runtime formatting mirroring `python_gen.py` (spacing, integer/float rendering, booleans as `true`/`false`, dataclass formatting, nested lists/sets/maps).
  * `write [record|records] as json to file <path>`
  * File operations: `write file`, `append file`, `copy file`, `move file`, `rename file`, `delete file`, `create directory`.
* **Collection Mutations**: `add <val> to <collection>`, `append <val> to <list>`, `remove <val> from <collection>`, `remove at <idx> from <list>`.
* **Module Imports**: `use <module>` resolves sibling modules in the same directory, recursively transpiling dependencies.

### Expressions
* **Literals**: Integer (`Int`), Floating-point (`Float`), String (`String`), Boolean (`true` / `false`), `nothing` (`None`).
* **Arithmetic & Logic**: `+`, `-`, `*`, `/` (float division), `//` (integer division via `_meme_int_div`), `%` (Euclidean modulo via `_meme_int_mod`), short-circuiting `and`, `or`, and `not`.
* **Comparisons**: `==`, `!=`, `<`, `<=`, `>`, `>=`.
* **String Operations**: String concatenation (`+`), `length of string`, `char at <idx> of <s>`, `slice <s> from <start> to <end>`, `index of <subseq> in <s>`, `split <s> with <delim>`, `number of <s>` (codepoint), `character of <code>`, `is digit`, `is letter`, `is uppercase`, `is lowercase`.
* **Optional Types**: `value of <opt>` (checked unwrap), `value of <opt> or else <default>` (lazy fallback unwrap via `_meme_unwrap_or_else`), `<opt> is nothing`, `<opt> is not nothing`.
* **Collections**: List literals `[...]`, Set literals `{...}`, Map literals `{"k": v}`, list/map indexing `m[k]`, `contains`, `keys of`, `values of`.
* **Cryptography & Math**: `sha256 of <expr>` (via Python `hashlib`), `abs`, `min`, `max`, `round`, `floor`, `ceil`.
* **CLI Arguments**: `argument count`, `argument at <idx>`.
* **File & JSON Reading**:
  * `read string from file <path>` / `read lines from file <path>` (both checked and optional variants)
  * `read json list from file <path>`
  * `read json record <Record> from file <path>`
  * `read json records <Record> from file <path>`

---

## 3. Refusal Rules

The transpiler enforces strict fail-fast rules to guarantee correctness:

1. **Type Checker Failures**:
   * Any program that does not pass `checker.meme` type verification is refused immediately:
     ```
     [Static Verification Error] line L: <type mismatch / undefined symbol>
     ```
   * Process exits with code 1; no invalid Python code is ever emitted.
2. **Out-of-Scope Language Constructs**:
   * If an AST node represents an out-of-scope construct (e.g., `opaque` node or unhandled grammar), it is refused:
     ```
     transpile: construct '<kind>' is outside the transpiler subset (line L)
     ```
3. **Parent-Relative Module Imports**:
   * Sibling imports (`use helper`) are fully supported.
   * Parent-relative imports (e.g., `use ../other`) are explicitly outside the scope of this self-hosting rung and are refused cleanly:
     ```
     transpile: construct 'parent-relative use' is outside the transpiler subset (line L)
     ```

---

## 4. Oracle Methodology & A == B Parity Evidence

### The Invariant
For every zero-opaque-node program accepted by the parser, our transpiled output ($B$) and the real compiler's Python backend output ($A$) produce **byte-identical standard output** given the same standard input:
$$\text{stdout}(A) == \text{stdout}(B)$$

### Verified Demo Programs
All 5 canonical demo programs were verified against the real compiler (`uv run --project /mnt/ssd/projects/meme meme compile --target python --provider heuristic`):

| Demo Program | Features Demonstrated | $A == B$ Result |
| :--- | :--- | :---: |
| `hello.meme` | String literals, runtime prelude formatting, stdout print | **MATCH (0 diff)** |
| `fizzbuzz.meme` | While loops, arithmetic modulo `%`, branching (`if`/`else if`), text formatting | **MATCH (0 diff)** |
| `538_recursive_optional.meme` | Recursive dataclass record types, optional parent chaining, lazy `or else` unwrap, functions | **MATCH (0 diff)** |
| `512_cli_argument_router.meme` | Multi-branch CLI routing, `argument count`, `argument at`, functions, records | **MATCH (0 diff)** |
| `541_sha256.meme` | Standard test vectors, SHA-256 hashing via `_hashlib`, bitwise operations | **MATCH (0 diff)** |

*(Note: `512_cli_argument_router.meme` was tested across 0 arguments, 1 argument `help`, and 2 arguments `greet Alice`, yielding byte-identical results in all invocations).*

---

## 5. Building & Testing

### Building the Native Binary
Compile `main.meme` into the native binary `transpiler_bin`:
```bash
uv run --project /mnt/ssd/projects/meme meme build main.meme -o transpiler_bin
```

### Running Test Suites Individually
Run the test suite across targets using `meme test`:

```bash
# 1. Python Target
uv run --project /mnt/ssd/projects/meme meme test --provider heuristic --target python

# 2. Rust Target
uv run --project /mnt/ssd/projects/meme meme test --provider heuristic --target rust

# 3. C++ Target
uv run --project /mnt/ssd/projects/meme meme test --provider heuristic --target cpp
```

All 2 test suites (`01_unit_test.meme` and `02_oracle_structural_test.meme`) pass with 0 failures across each individual target.

## Subset refusals (verified clean)

- `format <x> with N decimals` — refused (batch-C backlog).
- Programs the transpiler accepts produce stdout BYTE-IDENTICAL to the real
  compiler's python backend (oracle-verified: hello, fizzbuzz, 538 recursive
  optional, 539 json collections, 540 nested records + delete file, 541
  sha256, 512 argv router).
