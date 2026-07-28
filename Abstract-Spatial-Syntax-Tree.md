# Abstract Spatial Syntax Tree



## 1. Purpose of this page

This page documents `eoh-ast`, the crate defining Eye of Horus's Abstract
Syntax Tree. The term "Abstract Spatial Syntax Tree" (rather than the more
generic "AST") reflects a genuine property of this tree, not just a
thematic naming choice: because every declaration in the language is
fundamentally about spatial position or spatial relationship, the tree's
node types are dominated by geometric vocabulary (vertices, shapes, edges,
pulses) rather than the generic statement/expression vocabulary that
dominates a conventional language's AST. This page explains the tree's
structure, why it is shaped this way, and how span information propagates
through it for diagnostics.

## 2. Design principles behind the AST

Three principles governed the AST's design:

1. **Every node carries a `Span`.** Without exception, every `Item`,
   `Expr`, `Stmt`, and `Block` node includes source-location information
   sufficient to point a diagnostic at the exact source text it came from.
   This is not optional metadata — it is a structural requirement enforced
   by the type definitions themselves (there is no AST node variant without
   a `span` field).
2. **The tree is `serde`-serializable.** Every node type derives
   `Serialize`/`Deserialize`. This is what makes `eoh ast file.eoh`
   (producing pretty-printed JSON) and `CompileOptions::dump_mir`-style
   debugging tooling possible without writing bespoke serialization code —
   see [Getting Started](Getting-Started) §7.
3. **The tree separates *declarative items* from *computational
   expressions* structurally**, mirroring the two-tier grammar described in
   [Parser Design](Parser-Design) §3.1. This is a deliberate acknowledgment
   that Eye of Horus is not (yet, and possibly not ever) a
   general-purpose expression-oriented language in the way Rust or ML-family
   languages are — its declarative core (geometry) and its computational
   core (arithmetic, functions) are kept as clearly distinguishable node
   families.

## 3. The top-level shape

```mermaid
classDiagram
    class Module {
        +items: Vec~Item~
        +span: Span
    }

    class Item {
        <<enumeration>>
        Origin(OriginDecl)
        Vertex(VertexDecl)
        Edge(EdgeDecl)
        Shape(ShapeDecl)
        Pulse(PulseDecl)
        Function(FnDecl)
        Let(LetDecl)
        Import(ImportDecl)
    }

    Module "1" --> "*" Item
```

`Module` is the root of every parsed file: a flat `Vec<Item>` plus a span
covering the whole file. There is deliberately no nesting of modules within
modules at the AST level — multi-file composition (via `IMPORT`) is a
planned *linking* concern handled above the AST layer, not an AST-level
nesting concept. See [Repository Structure](Repository-Structure) §4 for
where module linking is expected to live once implemented.

## 4. Declaration node types

Each `Item` variant wraps a dedicated struct, one per declaration kind
introduced in [Language Concepts](Language-Concepts) §3:

| Item variant | Struct | Key fields |
|---|---|---|
| `Origin` | `OriginDecl` | `x, y, z: Expr` |
| `Vertex` | `VertexDecl` | `name: String`, `x, y, z: Expr` |
| `Edge` | `EdgeDecl` | `from: String`, `to: String` |
| `Shape` | `ShapeDecl` | `name: String`, `kind: ShapeKindAst`, `vertices: Vec<String>`, `param: Option<Expr>` |
| `Pulse` | `PulseDecl` | `origin: String`, `velocity: Option<Expr>` |
| `Function` | `FnDecl` | `name: String`, `params: Vec<Param>`, `return_type: Option<TypeAnnotation>`, `body: Block` |
| `Let` | `LetDecl` | `name: String`, `ty: Option<TypeAnnotation>`, `value: Expr` |
| `Import` | `ImportDecl` | `path: String` |

A design detail worth noting: `VertexDecl`'s `x, y, z` fields are typed as
`Expr`, not `f64`, even though the overwhelming majority of vertex
declarations in practice use literal numeric coordinates. This is
deliberate future-proofing: it allows a vertex position to eventually be
computed (`VERTEX A scale * 2.0, 0.0, 0.0`) without a grammar or AST schema
change — the computation is simply not yet exercised by the type checker
or lowering pass for anything beyond literals and simple arithmetic (see
[Compiler Architecture](Compiler-Architecture) §5).

## 5. Expression and statement node types

```mermaid
classDiagram
    class Expr {
        +kind: ExprKind
        +span: Span
    }
    class ExprKind {
        <<enumeration>>
        Float(f64)
        Bool(bool)
        Str(String)
        Ident(String)
        BinOp(Box~Expr~, BinOp, Box~Expr~)
        UnOp(UnOp, Box~Expr~)
        Call
        Block(Block)
        If
    }
    class Stmt {
        +kind: StmtKind
        +span: Span
    }
    class StmtKind {
        <<enumeration>>
        Let(LetDecl)
        Expr(Expr)
        Return(Option~Expr~)
        Break
        Continue
        Loop(Block)
    }
    class Block {
        +stmts: Vec~Stmt~
        +tail: Option~Box~Expr~~
        +span: Span
    }

    Expr --> ExprKind
    Stmt --> StmtKind
    Block --> Stmt
    ExprKind --> Block : Block, If variants
```

`ExprKind::Call { callee: Box<Expr>, args: Vec<Expr> }` uses a boxed
`Expr` for the callee, rather than a plain `String` function name, to keep
the door open for higher-order or computed-callee expressions in the
future — though the current parser only ever constructs `callee` as a bare
`Ident` (see [Parser Design](Parser-Design) §3.2's `parse_primary`). This
mirrors the `VertexDecl` coordinate-typing decision in §4: the AST schema
anticipates generality the current front end does not yet exercise, rather
than the reverse (front end anticipating an AST that does not yet exist).

## 6. Span propagation and the "smallest covering span" rule

Every AST node's span is computed by one of two rules:

1. **Leaf nodes** (literals, identifiers) take the span of their originating
   token directly.
2. **Composite nodes** take the smallest span that covers all of their
   children, computed via `Span::merge` (see
   [Spatial Execution Model](Spatial-Execution-Model) — actually defined in
   `eoh-core::span::Span`, used throughout the toolchain): `Span::merge`
   takes the min of two spans' start offsets and the max of their end
   offsets, provided both spans share the same `file_id`.

This "smallest covering span" discipline is what lets a diagnostic for,
say, a malformed binary expression underline exactly the expression's
extent in source — no more, no less — regardless of how deeply nested the
expression is.

## 7. A worked example: AST for a vertex declaration

Given the source:

```eoh
VERTEX A -1.0, 2.0, 3.0
```

The parser produces (shown as simplified pseudo-JSON, matching the actual
shape of `eoh ast`'s output):

```json
{
  "Vertex": {
    "name": "A",
    "x": { "kind": { "UnOp": ["Neg", { "kind": { "Float": 1.0 }, "span": {...} }] }, "span": {...} },
    "y": { "kind": { "Float": 2.0 }, "span": {...} },
    "z": { "kind": { "Float": 3.0 }, "span": {...} },
    "span": {...}
  }
}
```

Note the `UnOp: Neg` wrapper around the `x` field's value — this is the
direct AST-level consequence of the lexer's context-free treatment of `-`
described in [Parser Design](Parser-Design) §2.3: the AST never contains a
literal negative float, only positive floats optionally wrapped in
`UnOp(Neg, ...)`. Any code walking the AST (the type checker, the lowering
pass, a future static analyzer) must account for this representation rather
than assuming `Float(f64)` can hold a negative value directly — though
nothing prevents it structurally, by construction the parser never
produces one.

## 8. Consumers of the AST

| Consumer | What it does with the AST | Detail page |
|---|---|---|
| `eoh-compiler::resolver` | Walks `Item`s, collects declared names | [Compiler Architecture](Compiler-Architecture) §3 |
| `eoh-compiler::typeck` | Walks `Item`s, validates structural constraints | [Compiler Architecture](Compiler-Architecture) §4 |
| `eoh-compiler::lower` | Recursively lowers `Item`/`Expr`/`Stmt` into MIR instructions | [Compiler Architecture](Compiler-Architecture) §5 |
| `eoh-cli::cmd_ast` | Serializes the whole `Module` to JSON (or Rust debug format) for inspection | [Getting Started](Getting-Started) §6 |
| `eoh-lsp` (planned) | Will walk the AST to provide hover/completion/diagnostics | [Repository Structure](Repository-Structure) §5 |

## 9. Best Practices

- **When adding a new AST node, give it a `span` field even if you cannot
  imagine needing it yet.** Retrofitting span tracking onto a node that was
  designed without it is significantly more disruptive than including it
  from the start — every consumer that pattern-matches on the node type
  needs updating.
- **Prefer boxed recursive fields (`Box<Expr>`) over introducing an
  auxiliary node-index/arena scheme** unless profiling demonstrates the
  tree is a performance bottleneck (see [Performance](Performance)) — the
  current AST's size and program complexity do not justify the added
  implementation complexity of an arena-based representation.
- **When serializing the AST for tooling, prefer the existing `serde`
  derive over hand-written serialization** — consistency with the rest of
  the toolchain's debugging output (`dump_mir`, bytecode JSON) matters more
  than any marginal format customization a hand-written serializer might
  offer.

## 10. Implementation Notes

- `TypeAnnotation` is currently just a wrapped `String` (the type name) —
  there is no structured representation of, e.g., generic type parameters
  or compound types, because the current type system
  ([Type System](Type-System)) does not yet support them. Extending
  `TypeAnnotation` into a richer enum is anticipated as part of Roadmap
  Phase 2's full type-inference work.
- `ShapeKindAst` (in `eoh-ast`) is a distinct enum from `ShapeKind` (in
  `eoh-core::primitives`) — the AST-level enum tracks what the *parser*
  recognized syntactically, while the core-level enum is what the
  *runtime/geometry* layer operates on. They are kept separate
  deliberately so that a future syntax change (e.g., renaming
  `SHAPE_TETRA` to something else) would not require touching
  `eoh-core`'s geometry logic at all.

## 11. Future Improvements

- Introduce an arena-based AST representation if profiling
  ([Performance](Performance)) demonstrates that `Box`-per-node allocation
  overhead matters for realistically sized programs — not undertaken
  preemptively, per the project's general stance against premature
  optimization (see [Design Principles](Design-Principles) §4).
- Extend `TypeAnnotation` into a structured type-expression AST once
  full type inference work begins (Roadmap Phase 2).
- Add AST visitor/fold traits to reduce the amount of manual recursive
  pattern-matching duplicated across the resolver, type checker, and
  lowering pass — currently each of these three consumers independently
  implements its own tree walk.

---

## Footer

**Eye of Horus Wiki** · Page 8 of 20 · *Abstract Spatial Syntax Tree*
Maintained alongside the reference implementation at
[github.com/Ciprian-LocalPulse/Eye-of-Horus](https://github.com/Ciprian-LocalPulse/Eye-of-Horus).
Licensed under Apache-2.0.

**Previous:** [← Parser Design](Parser-Design) · **Next:** [Intermediate Representation →](Intermediate-Representation)
