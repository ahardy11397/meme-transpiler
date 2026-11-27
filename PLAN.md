# PLAN — meme-transpiler: target-code generation from the parse tree (self-hosting step 10)

The compiler's BACK half, in Memelang: parse + type-check a .meme file
(vendored parser + checker), then TRANSPPILE the tree to Python 3 source
that, when run, is behaviorally identical to what the real compiler's
python backend produces for the same program. Self-hosting step 10 —
rung 10 of the ladder; this is the last major piece before single-binary
distribution.

THE ORACLE (the whole rung in one sentence): for every zero-opaque-node
program the parser accepts, our transpiled output and the REAL compiler's
python output must produce BYTE-IDENTICAL stdout given the same stdin.

Language docs: /mnt/ssd/projects/meme/docs/WRITING_GUIDE.md and
docs/TUTORIAL.md. The real compiler's python backend is the behavioral
reference: /mnt/ssd/projects/meme/src/memelang/codegen/python_gen.py and
its runtime helpers — READ THEM for the constructs you transpile; the
generated code shape need not match, the BEHAVIOR must. Compiler commands:
`uv run --project /mnt/ssd/projects/meme meme ...`.

## Ground rules (non-negotiable)

- Work ONLY in this repo. NO git commits — leave changes for review.
- 100% Memelang for the transpiler logic.
- Every construct must parse with `--provider heuristic`.
- FOREGROUND runs for individual targets; coordinator runs the full matrix.
- Vendored modules (lexer, keywords, ast, expr, stmt, checker): do not
  refactor. Additive helpers only.
- NO new language features. Clone-light (line-list accumulation, joined once).
- If a construct is beyond scope, refuse cleanly: `transpile: construct
  '<kind>' is outside the transpiler subset (line L)` + exit 1. NEVER
  emit wrong code silently.

## CLI (thin argv router in main.meme)

    transpile <file.meme> -o <out.py>   # emit Python 3 source (requires verify-clean: type errors -> report + exit 1)
    check <file.meme>                   # the inherited verify command (from the checker)

## Transpilation subset (core grammar, the parser's typed nodes)

Statements: record defs (dataclass-like plain classes with __init__ +
__eq__ + __repr__ if needed for print), functions (def with params),
define/set, print (mirroring the real runtime's print formatting EXACTLY —
spacing, float rendering, Bool as true/false or True/False per the real
backend — CHECK python_gen.py, mirror it), if/else, for-each (sorted
deterministic order for maps/sets — mirror the real backend's iteration
order), for-from, while, return, exit with code, use (transpile each used
module and import it — same-directory module files; parent-relative use
is out of scope for this rung: refuse cleanly), call statements,
add/remove.

Expressions: the checker's full inferred surface — arithmetic (mirror the
real backend's Int/Float division and promotion semantics EXACTLY),
comparisons, and/or/not (short-circuit), string concat, length of, char
at, slice, index of, list/set/map literals and indexing (map index on
missing key: mirror the real backend's behavior), record init and field
access, calls (same-file + used modules), read String/Int/Float,
sha256 of (hashlib), read file string, read json list/record (json
module; Optional handling mirroring the real runtime), argument/argument
count.

Determinism rules: sorted map/set iteration order must match the real
backend exactly (it sorts keys by the meme-level rules — mirror
python_gen.py's approach). Float formatting must match exactly.

## Tests — tests/meme/*.meme, `meme test`

- Transpiler unit tests in meme: transpile small fixed programs (as
  literal strings written to tests/tmp/) and assert exact properties of
  the emitted python (contains the right def, the right print call shape,
  etc. — structural assertions, not full-text snapshots).
- INVARIANT: emit-then-run requires python; do it in the demo, and in
  tests assert the transpiler is deterministic: transpile(x) twice ->
  identical output.
- Oracle pair (in-repo where possible): copy real examples (538, 541,
  512, hello, fizzbuzz) into tests/tmp/; assert the transpiler succeeds
  on each and that its output contains the expected count of `def`s /
  prints (light structural checks; the BYTE-ORACLE against the real
  compiler runs in the demo + coordinator verification, not in meme tests).
- Type-error program -> transpile refuses with the checker's error.
- Out-of-scope construct (parent-relative use) -> clean refusal, exit 1.
- Fixtures in tests/tmp/, cleaned up.

## Acceptance ("done means")

1. `meme test` python — 0 failed; rust/cpp individually green; coordinator
   runs the full six-target matrix (the transpiler is a meme program like
   any other).
2. `meme build main.meme -o transpiler_bin` — THE DEMO: for each of at
   least 4 real programs (hello, fizzbuzz, 538, 512 — with stdin fixtures
   where needed):
   a. real compiler: `meme compile --target python` + run -> stdout A
   b. our binary: `./transpiler_bin transpile prog.meme -o out.py` + run -> stdout B
   c. A == B byte-for-byte.
   Include one program with records + JSON I/O (538) and one with
   functions + argv (512).
3. README: commands, the subset, the refusal rules, oracle methodology,
   test instructions.
4. Final message: files, test counts, transcript with the A==B evidence,
   deviations.
