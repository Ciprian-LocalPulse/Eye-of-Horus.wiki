# Type System


## 1. Purpose of this page, and a direct statement of scope

This page documents what Eye of Horus's type system currently checks,
what it does not check, and the open theoretical question — Turing
completeness of the executable core — that the language's future type and
control-flow design bears directly on. Readers expecting a
Hindley–Milner-style account of let-polymorphism, unification, and
principal types will not find one here, because the current implementation
does not have one yet. This page describes the real, current, and
honestly smaller system, and clearly separates it from the aspirational
design discussed in the roadmap.

## 2. What "type checking" currently means in Eye of Horus

`eoh_compiler::typeck::check(module: &Module) -> EohResult<()>`
(introduced in [Compiler Architecture](Compiler-Architecture) §4) performs
**structural validation**, not type inference or unification. Concretely,
it checks exactly two families of constraints:

| Check | Enforced by | Failure |
|---|---|---|
| Every `PULSE_HIGGS` origin names a previously declared `VERTEX` | `typeck::check` | `EohError::Type` |
| Every `SHAPE_*` declaration has the vertex count its kind requires | `Shape::validate_vertex_count` (`eoh-core`) | `EohError::Geometry` |

There is currently **no** checking of:

- Expression type compatibility (e.g., whether `1.0 + "hello"` is
  rejected) — the lowering pass (§6) will attempt to lower such an
  expression and either produce nonsensical bytecode or fail at the
  MIR-lowering stage with `EohError::NotImplemented`, not at a dedicated
  type-checking stage with a clear type-mismatch diagnostic.
- Function parameter/argument type matching.
- Return-type conformance between a `FN`'s declared return type and its
  body's actual value.

This is stated plainly because it is easy, from the presence of type
*annotations* in the grammar (`LET x: Float = ...`, `FN f(a: Float) ->
Float`), to assume a fuller type system exists than actually does. The
annotations are parsed and stored in the AST (see
[Abstract Spatial Syntax Tree](Abstract-Spatial-Syntax-Tree) §4's
`TypeAnnotation`), but are **not yet consulted** by any checking pass.

## 3. Value domain

The types that do exist at the value level (as opposed to the
annotation/syntax level) are the five `Value` variants used by the VM (see
[Spatial Execution Model](Spatial-Execution-Model) §2):

```
Value ::= Float(f64) | Bool(bool) | Str(String) | Coord(Coord3D) | Unit
```

Plus two implicit "declarative" types that exist only at the AST/type-check
level, not as runtime `Value`s: **Vertex** (the implicit type of a
`VERTEX` declaration) and **Shape** (the implicit type of a `SHAPE_*`
declaration). Neither of these currently participates in any expression
context — you cannot, for instance, write an expression that evaluates to
a `Shape` and pass it as a function argument. They exist purely as
declaration-level concepts.

## 4. Coordinate domain validation as a de facto type constraint

Although not framed as "type checking" in the codebase, `Coord3D::new`'s
finiteness and magnitude validation (see
[Coordinate System](Coordinate-System) §2) functions as a de facto
refinement type: every `Coord3D` value in the system is guaranteed, by
construction, to satisfy `is_finite() && |component| <= MAX_COORD`. This
is arguably the single strongest type-level guarantee the current system
provides — stronger, in a formal sense, than the structural checks in §2,
because it is enforced by the type's only constructor rather than by a
separate, skippable checking pass.

## 5. Shape vertex-count constraints as dependent-count typing

The vertex-count rules in §2's second row (exactly 4 for `SHAPE_TETRA`,
exactly 12 for `SHAPE_ICOSA`, at least 3 for `SHAPE_POLY`) are, informally,
a lightweight form of dependent typing — the validity of a `Shape` value
depends on a runtime-computed property (the length of its `vertices`
vector) rather than being fully determined by its syntactic type alone.
The current implementation checks this dynamically (at type-check time,
which for this project's pipeline occurs before code generation, so it is
still a compile-time check in the relevant sense — see
[Compiler Architecture](Compiler-Architecture) §4), rather than through any
static, arity-indexed type-level mechanism (e.g., const generics encoding
vertex count in the type itself). This is an intentional simplicity choice
for the current stage, not a limitation the project is unaware of.

## 6. Control flow: parses, but is not (yet) executable — and why this matters for Turing-completeness

This is the most consequential open item on this page.

**Status:** `IF`/`ELSE`, `LOOP`, `BREAK`, and `CONTINUE` are fully present
in the grammar and parse into well-formed AST nodes
(`ExprKind::If`, `StmtKind::Loop`, `StmtKind::Break`, `StmtKind::Continue`
— see [Abstract Spatial Syntax Tree](Abstract-Spatial-Syntax-Tree) §5).
**However, `eoh-compiler::lower` does not yet lower these constructs into
executable bytecode** — the lowering pass's expression-lowering function
returns `EohError::NotImplemented("expression form not yet lowered")` for
`ExprKind::If`, and loop-related statement kinds are currently silent
no-ops in the statement-lowering function, not translated into the
`Jump`/`JumpIf` bytecode instructions that exist and are implemented at
the VM level (see [Spatial Execution Model](Spatial-Execution-Model) §4).

```mermaid
flowchart LR
    A["IF/LOOP source text"] -->|"lexes correctly"| B["Tokens"]
    B -->|"parses correctly"| C["AST nodes\n(ExprKind::If, StmtKind::Loop)"]
    C -->|"NOT YET lowered"| D["MIR instructions"]
    D -.->|"Jump/JumpIf exist\nin the VM, unused\nby this path"| E["VM dispatch"]

    style D stroke-dasharray: 5 5,stroke:#e94560
```

**Direct consequence for the Turing-completeness question:** because the
executable subset of the language currently has no conditional branching
or iteration reachable from source code, the current executable core is
closer in expressive power to a straight-line arithmetic and declaration
DSL than to a general-purpose language. **This project makes no claim,
in either direction, about Turing-completeness of the current executable
core** — the honest answer is that the question does not yet have a
well-formed executable subject to evaluate, since the constructs that
would typically be load-bearing for such an analysis (unbounded iteration,
conditional branching) are not yet wired into execution. Once control flow
is lowered (Roadmap Phase 1), establishing (or refuting) Turing-completeness
becomes a well-posed question the project intends to investigate formally
rather than assume. See [FAQ](FAQ) for how this is communicated to
newcomers who ask directly.

## 7. Comparison: current system vs. a conventional statically-typed language

| Property | Conventional statically-typed language (e.g. Rust, ML) | Eye of Horus (current) |
|---|---|---|
| Expression type checking | Full inference/unification | Not implemented |
| Function signature checking | Enforced at call sites | Not implemented |
| Refinement/validated types | Sometimes, via smart constructors | Yes, for `Coord3D` (§4) |
| Dependent/arity-indexed types | Rare, usually via advanced type-level features | Informal, dynamic (§5) |
| Soundness proof | Common for mature languages | Not attempted; premature given §2's scope |
| Turing-completeness | Established, well-known | Open question, not yet well-posed (§6) |

## 8. Best Practices

- **Do not write Eye of Horus code assuming expression-level type errors
  will be caught before execution.** Passing a `Str` where a `Float` is
  expected, for instance, will not currently be rejected by the type
  checker — it will surface as a runtime failure or unexpected VM
  behavior. Treat this as a currently-real constraint on what "type-safe"
  means for this language today.
- **Treat `LET x: Float = ...` type annotations as documentation, not
  enforcement**, until §2's checking is extended to consult them — writing
  an annotation that does not match the actual value's runtime type will
  not currently be caught.
- **Do not attempt to use `IF`/`LOOP` for anything beyond exploring the
  parser/AST** — since they are not lowered to executable bytecode (§6),
  any program relying on them for actual control flow will silently
  produce different behavior than the source text suggests (the branches/
  loop bodies are effectively skipped, not executed conditionally).

## 9. Implementation Notes

- The precise `EohError::NotImplemented` message for unlowerable
  expression forms is a single generic string
  ("expression form not yet lowered"), not differentiated per construct —
  a contributor debugging a lowering failure should cross-reference the
  AST (`eoh ast`) to determine which specific construct triggered it,
  since the error message alone does not disambiguate.
- `resolver::resolve` (§3 of [Compiler Architecture](Compiler-Architecture))
  and `typeck::check` are separate passes specifically so that full
  reference resolution and full type inference can be developed
  independently in future phases without needing to be
  simultaneously overhauled.

## 10. Future Improvements

- Lower `IF`/`ELSE` into `JumpIf`-based branching MIR, and `LOOP`/`BREAK`/
  `CONTINUE` into `Jump`-based loop MIR — Roadmap Phase 1, the single
  highest-priority item for unblocking the Turing-completeness
  investigation in §6.
- Extend `typeck::check` to perform actual expression-level type checking
  against `TypeAnnotation`s, moving toward genuine static typing rather
  than the current purely structural checks — Roadmap Phase 2.
- Once control flow lands, formally investigate (and publish, whichever
  direction the answer goes) whether the resulting executable core is
  Turing-complete, partially recursive, or strictly weaker — tracked as an
  explicit open research deliverable, not an assumed conclusion.
- Consider whether `Vertex` and `Shape` should become genuine
  expression-level types (participating in function signatures, being
  passed as values) as part of the Phase 2 type-system overhaul.

---

## Footer

**Eye of Horus Wiki** · Page 13 of 20 · *Type System*
Maintained alongside the reference implementation at
[github.com/Ciprian-LocalPulse/Eye-of-Horus](https://github.com/Ciprian-LocalPulse/Eye-of-Horus).
Licensed under Apache-2.0.

**Previous:** [← Coordinate System](Coordinate-System) · **Next:** [Standard Library →](Standard-Library)
