# Getting Started

> **Navigation:** [Home](Home) · Getting Started · [Language Concepts](Language-Concepts) · [Project Architecture](Project-Architecture) · [Spatial Execution Model](Spatial-Execution-Model) · [Compiler Architecture](Compiler-Architecture) · [Parser Design](Parser-Design) · [Abstract Spatial Syntax Tree](Abstract-Spatial-Syntax-Tree) · [Intermediate Representation](Intermediate-Representation) · [Pulse Engine](Pulse-Engine) · [Memory Model](Memory-Model) · [Coordinate System](Coordinate-System) · [Type System](Type-System) · [Standard Library](Standard-Library) · [Repository Structure](Repository-Structure) · [Design Principles](Design-Principles) · [Performance](Performance) · [Contributing](Contributing) · [FAQ](FAQ) · [Glossary](Glossary)

---

## 1. Purpose of this page

This page takes a reader from zero to a running Eye of Horus program on
their own machine, and from there to a working understanding of what each
piece of tooling does. It assumes familiarity with a command line and with
at least one other programming language, but no prior exposure to Eye of
Horus, Rust, or spatial/geometric programming models.

If you want conceptual grounding *before* running code, read
[Language Concepts](Language-Concepts) first — the two pages are designed
to be read in either order, with cross-links bridging them.

## 2. Prerequisites

| Requirement | Version | Purpose |
|---|---|---|
| Rust toolchain (`rustc`, `cargo`) | 1.75 or later, 2021 edition | Building the reference implementation |
| Git | any recent version | Cloning the repository |
| A text editor with Markdown/plain-text support | any | Writing `.eoh` source files |
| (Optional) VS Code | any recent version | Syntax highlighting via the bundled extension — see [Repository Structure](Repository-Structure) |

Eye of Horus's reference implementation has **no runtime dependency beyond
the Rust standard library and the crates listed in the workspace
`Cargo.toml`** — there is no separate interpreter runtime, no Docker image,
and no external service required to compile or execute a `.eoh` program
locally.

## 3. Installation

```bash
git clone https://github.com/Ciprian-LocalPulse/Eye-of-Horus.git
cd Eye-of-Horus
cargo build --workspace --release
```

This builds all nine crates in the workspace (see
[Repository Structure](Repository-Structure) for what each one does). The
CLI binary will be at `target/release/eoh`. You can either add this to your
`PATH`, or invoke it throughout this guide via `cargo run -p eoh-cli --`.

Verify the build:

```bash
cargo test --workspace
```

You should see all tests pass. If any fail, please file an issue — this
guide assumes a clean build against the versions in Section 2.

## 4. Your first program: a single activated point

Create a file `hello.eoh`:

```eoh
// hello.eoh — the smallest complete Eye of Horus program.

ORIGIN 0.0, 0.0, 0.0
VERTEX HELLO 0.0, 0.0, 0.0
PULSE_HIGGS HELLO, v=1.0
```

Run it:

```bash
eoh run hello.eoh
```

Expected output:

```text
✓  executed in N ticks, 1 field cells occupied, 1 active pulses
```

### What just happened

1. `ORIGIN 0.0, 0.0, 0.0` establishes the coordinate origin for this
   module's spatial reasoning (see [Coordinate System](Coordinate-System)).
2. `VERTEX HELLO 0.0, 0.0, 0.0` declares a named point, `HELLO`, at the same
   position as the origin.
3. `PULSE_HIGGS HELLO, v=1.0` emits a Higgs pulse — an expanding activation
   wavefront — from `HELLO`, propagating at velocity `1.0` spatial units
   per simulation tick (see [Pulse Engine](Pulse-Engine)).

Because the pulse originates exactly at `HELLO`'s own position, `HELLO` is
activated immediately (distance zero is always within any non-negative
radius). This is the simplest possible activation event the language can
express.

## 5. A geometrically meaningful example: a tetrahedron

```eoh
// tetrahedron.eoh — four vertices, a solid, and a pulse that must
// travel a nonzero distance before activation occurs.

ORIGIN 0.0, 0.0, 0.0

VERTEX A 1.0, 1.0, 1.0
VERTEX B 1.0, -1.0, -1.0
VERTEX C -1.0, 1.0, -1.0
VERTEX D -1.0, -1.0, 1.0

EDGE A -> B
EDGE A -> C
EDGE A -> D
EDGE B -> C
EDGE B -> D
EDGE C -> D

SHAPE_TETRA T1 A, B, C, D

PULSE_HIGGS A, v=1.618
```

Run it:

```bash
eoh run tetrahedron.eoh
```

Here, the pulse originates at vertex `A` and must propagate outward before
it reaches `B`, `C`, and `D` — each at Euclidean distance `2√2 ≈ 2.828` from
`A`. At velocity `φ ≈ 1.618`, the wavefront reaches them at simulation tick
`t ≈ 2.828 / 1.618 ≈ 1.75`, i.e. by tick 2. See
[Pulse Engine](Pulse-Engine) §3 for the exact activation formula and a
worked timing diagram for this precise example.

## 6. The `eoh` command-line tool

The `eoh` CLI is your primary interface to the entire toolchain. All
subcommands operate on `.eoh` source files or, where noted, on compiled
`.eohbc` bytecode images.

```mermaid
flowchart TD
    A["eoh check file.eoh"] -->|"type-check only, no output file"| B["✓ / ✗ diagnostics"]
    C["eoh build file.eoh -o out.eohbc"] -->|"full pipeline, no execution"| D["out.eohbc bytecode image"]
    E["eoh run file.eoh"] -->|"compile + execute"| F["VM execution summary"]
    G["eoh lex file.eoh"] -->|"debug: raw token stream"| H["token list"]
    I["eoh ast file.eoh"] -->|"debug: parsed AST as JSON"| J["AST JSON"]
    K["eoh status"] -->|"implementation status report"| L["status table"]
```

| Command | Purpose | Typical use |
|---|---|---|
| `eoh check <file>` | Run lex → parse → resolve → type-check, report errors, produce no output artifact | Fast feedback loop while editing |
| `eoh build <file> [-o out] [-O level]` | Full pipeline through bytecode emission | Producing a `.eohbc` artifact to inspect or archive |
| `eoh run <file> [-O level]` | Compile and immediately execute on the spatial VM | Everyday development and testing |
| `eoh lex <file>` | Print the raw token stream | Debugging lexer issues, understanding tokenization |
| `eoh ast <file>` | Print the parsed AST as pretty JSON (or Rust debug format with `-v`) | Debugging parser issues, understanding tree shape |
| `eoh status` | Print the live implementation-status summary | Checking what's implemented before relying on a feature |
| `eoh version` | Print version, edition, license, and repository info | Bug reports, environment diagnostics |
| `eoh lsp` | Start the language server (currently a stub — see [Repository Structure](Repository-Structure)) | Editor integration, once implemented |

### Optimization levels

`build` and `run` accept `-O <0|1|2>`:

| Level | Passes applied | Effect |
|---|---|---|
| 0 | none | MIR is emitted to bytecode as-is |
| 1 | constant folding | Sequences like `PushFloat(2.0); PushFloat(3.0); Add` collapse to `PushFloat(5.0)` |
| 2 | constant folding + dead-code elimination | Instructions after an unconditional `Halt`/`Return` are pruned |

See [Compiler Architecture](Compiler-Architecture) §5 for the full
optimizer design and its current limitations.

## 7. Debugging workflow

A typical debugging loop when a `.eoh` program does not behave as expected:

```text
1. eoh check file.eoh         — confirms the program is even well-formed
2. eoh lex file.eoh           — if a syntax error is confusing, see the raw tokens
3. eoh ast file.eoh           — inspect the parsed structure; catches
                                 "I wrote the grammar wrong in my head" bugs
4. eoh run file.eoh -O0       — run unoptimized, so bytecode maps 1:1 to
                                 source structure for easier reasoning
5. eoh build file.eoh -o x.eohbc && cat x.eohbc
                               — inspect the emitted instruction sequence
                                 directly as JSON
```

This mirrors the diagnostic workflow described in more depth in
[Compiler Architecture](Compiler-Architecture) §7 ("Diagnosing pipeline
failures").

## 8. Project layout at a glance

```text
Eye-of-Horus/
├── crates/          Rust workspace — the reference implementation
├── spec/            Formal grammar + operational semantics
├── whitepaper/       Academic research paper
├── rfcs/             Design-decision records
├── book/             Long-form tutorial
├── examples/         Runnable .eoh programs
├── editors/vscode/   Syntax highlighting extension
└── website/          Documentation site scaffold
```

Full detail on every directory and crate is in
[Repository Structure](Repository-Structure).

## 9. Best Practices

- **Always run `eoh check` before `eoh run`** during iterative development
  — it gives faster feedback since it skips codegen and execution.
- **Prefer `-O0` while debugging**, and only enable optimization once your
  program's logic is confirmed correct — optimized bytecode is harder to
  map back to source.
- **Keep example programs small while learning.** The pulse-activation
  model's behavior is easiest to reason about with two or three vertices;
  build intuition before writing larger shape compositions.
- **Read compiler error messages as `EohError` variants**, not generic
  strings — the variant name (`Geometry`, `Lex`, `Parse`, `Type`,
  `Runtime`) tells you which pipeline stage failed, which narrows where to
  look. See [Compiler Architecture](Compiler-Architecture) §8 for the full
  error taxonomy.

## 10. Implementation Notes

- All CLI commands are implemented in `crates/eoh-cli/src/main.rs` as thin
  wrappers around the library crates (`eoh-lexer`, `eoh-parser`,
  `eoh-compiler`, `eoh-vm`) — the CLI itself contains no independent
  parsing or execution logic, which keeps behavior consistent between
  programmatic use (e.g. from `eoh-lsp` in the future) and CLI use.
- `eoh build`'s default output path is the input file with its extension
  replaced by `.eohbc` (e.g. `tetrahedron.eoh` → `tetrahedron.eohbc`) unless
  `-o` is given explicitly.
- Bytecode images are versioned (`BytecodeImage::version`); tooling should
  reject images with an unrecognized version rather than guess. See
  [Intermediate Representation](Intermediate-Representation) §6.

## 11. Future Improvements

- An interactive REPL (`eoh repl`) is planned for faster experimentation
  without a file round-trip — see the project roadmap, Phase 3.
- `eoh fmt`, a canonical source formatter, is planned to remove
  style-preference debates from code review — Phase 3.
- Richer diagnostic output (source snippets with underlined spans, similar
  to `rustc`'s error formatting) is planned to replace the current
  single-line error messages.

---

## Footer

**Eye of Horus Wiki** · Page 2 of 20 · *Getting Started*
Maintained alongside the reference implementation at
[github.com/Ciprian-LocalPulse/Eye-of-Horus](https://github.com/Ciprian-LocalPulse/Eye-of-Horus).
Licensed under Apache-2.0.

**Previous:** [← Home](Home) · **Next:** [Language Concepts →](Language-Concepts)
