<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Compiler Architecture</h1>
<blockquote>
<p><strong>Navigation:</strong> <a href="https://claude.ai/chat/Home">Home</a> · <a href="https://claude.ai/chat/Getting-Started">Getting Started</a> · <a href="https://claude.ai/chat/Language-Concepts">Language Concepts</a> · <a href="https://claude.ai/chat/Project-Architecture">Project Architecture</a> · <a href="https://claude.ai/chat/Spatial-Execution-Model">Spatial Execution Model</a> · Compiler Architecture · <a href="https://claude.ai/chat/Parser-Design">Parser Design</a> · <a href="https://claude.ai/chat/Abstract-Spatial-Syntax-Tree">Abstract Spatial Syntax Tree</a> · <a href="https://claude.ai/chat/Intermediate-Representation">Intermediate Representation</a> · <a href="https://claude.ai/chat/Pulse-Engine">Pulse Engine</a> · <a href="https://claude.ai/chat/Memory-Model">Memory Model</a> · <a href="https://claude.ai/chat/Coordinate-System">Coordinate System</a> · <a href="https://claude.ai/chat/Type-System">Type System</a> · <a href="https://claude.ai/chat/Standard-Library">Standard Library</a> · <a href="https://claude.ai/chat/Repository-Structure">Repository Structure</a> · <a href="https://claude.ai/chat/Design-Principles">Design Principles</a> · <a href="https://claude.ai/chat/Performance">Performance</a> · <a href="https://claude.ai/chat/Contributing">Contributing</a> · <a href="https://claude.ai/chat/FAQ">FAQ</a> · <a href="https://claude.ai/chat/Glossary">Glossary</a></p>
</blockquote>
<hr>
<h2>1. Purpose of this page</h2>
<p>This page details the <code>eoh-compiler</code> crate: the middle-end and back-end of
the pipeline, responsible for turning a parsed AST into an executable
bytecode image. It covers each pipeline stage's internal design, the
rationale for their ordering, and the diagnostic workflow for tracing a
failure back to its originating stage. For the front-end stages (lexing,
parsing), see <a href="https://claude.ai/chat/Parser-Design">Parser Design</a>. For the bytecode format
itself, see <a href="https://claude.ai/chat/Intermediate-Representation">Intermediate Representation</a>.</p>
<h2>2. The <code>compile</code> entry point</h2>
<p><code>eoh_compiler::compile(source, file_id, opts) -&gt; EohResult&lt;CompileOutput&gt;</code>
is the single public entry point most consumers should use — the CLI's
<code>eoh check</code>, <code>eoh build</code>, and <code>eoh run</code> all call it, differing only in what
they do with the result and which <code>CompileOptions</code> they pass.</p>
<pre><code class="language-mermaid">flowchart TD
    A["source: &amp;str"] --&gt; B["Stage 1: lex()\n(eoh-lexer)"]
    B --&gt; C["Vec&amp;lt;Token&amp;gt;"]
    C --&gt; D["Stage 2: parse()\n(eoh-parser)"]
    D --&gt; E["Module (AST)"]
    E --&gt; F["Stage 3: resolver::resolve()"]
    F --&gt; G["Module (resolved)"]
    G --&gt; H["Stage 4: typeck::check()"]
    H --&gt; I["() or EohError::Type"]
    I --&gt; J["Stage 5: lower::lower()"]
    J --&gt; K["Mir"]
    K --&gt; L{"opts.opt_level &gt; 0?"}
    L --&gt;|yes| M["Stage 6: optimise::run()"]
    L --&gt;|no| N["Stage 7: emit::emit()"]
    M --&gt; N
    N --&gt; O["BytecodeImage"]
    O --&gt; P["CompileOutput { module, bytecode }"]

    style A fill:#0f3460,color:#fff
    style P fill:#e94560,color:#fff
</code></pre>
<p>Each numbered stage below corresponds to a module in
<code>crates/eoh-compiler/src/</code>: <code>resolver.rs</code>, <code>typeck.rs</code>, <code>lower.rs</code>,
<code>optimise.rs</code>, <code>emit.rs</code>, plus the bytecode schema in <code>bytecode.rs</code>.</p>
<h2>3. Stage 3 — Name resolution</h2>
<p><code>resolver::resolve(module: &amp;Module) -&gt; EohResult&lt;Module&gt;</code> walks every
top-level item and records declared names (<code>VERTEX</code>, <code>FN</code>, <code>LET</code>,
<code>SHAPE_*</code>) into a scope set. Its current implementation is intentionally
minimal — it validates that declarations are collected, and is the
designated extension point for future reference-checking (verifying that
every <code>Ident</code> expression resolves to a known declaration).</p>
<p><strong>Current scope:</strong> module-level only. There is no nested lexical scoping
below function-body level yet — this is a named limitation, tracked as
Roadmap Phase 2, and documented so that contributors do not assume block
scoping exists.</p>
<h2>4. Stage 4 — Type checking</h2>
<p><code>typeck::check(module: &amp;Module) -&gt; EohResult&lt;()&gt;</code> performs <strong>structural</strong>
validation rather than full type inference:</p>

Check | Rule | Failure mode
-- | -- | --
Pulse origin existence | Every PULSE_HIGGS origin must name a previously declared VERTEX | EohError::Type("PULSE_HIGGS references undefined vertex '...'")
Shape vertex counts | Enforced via Shape::validate_vertex_count (see Language Concepts §3.4) | EohError::Geometry(...)


<p>This directly supports the debugging workflow described in
<a href="https://claude.ai/chat/Getting-Started">Getting Started</a> §7: running <code>eoh check</code>, then <code>eoh ast</code>,
then <code>eoh run -O0</code> in sequence isolates which of these stages a given
failure originates from.</p>
<h2>8. The <code>CompileOptions</code> surface</h2>
<pre><code class="language-rust">pub struct CompileOptions {
    pub verbose: bool,            // emit log::debug! at each stage boundary
    pub opt_level: u8,            // 0, 1, or 2 -- see Section 6
    pub dump_mir: Option&lt;String&gt;, // write pretty-printed MIR JSON to this path
}
</code></pre>
<p><code>dump_mir</code> is particularly useful when debugging the lowering stage (§5) in
isolation: it writes the MIR <em>before</em> optimization runs, letting a
contributor compare pre- and post-optimization instruction sequences
directly by diffing the <code>dump_mir</code> output against <code>eoh build</code>'s final
<code>.eohbc</code> output.</p>
<h2>9. Best Practices</h2>
<ul>
<li><strong>When adding a new AST node, update all three of resolver, type
checker, and lowering pass in the same change</strong>, even if one of them is
initially a no-op for the new node — an AST node with lowering but no
type-check coverage (or vice versa) is a common source of confusing
"parses fine, fails mysteriously later" bugs.</li>
<li><strong>Prefer extending <code>EohError</code> variants over introducing new ad hoc error
types.</strong> The uniform error taxonomy in §7 is what makes the CLI's error
reporting and the planned LSP diagnostics (see
<a href="https://claude.ai/chat/Repository-Structure">Repository Structure</a> §5) consistent — a new
error type outside this taxonomy breaks that consistency.</li>
<li><strong>Write constant-folding test cases as end-to-end <code>eoh ast</code>/bytecode
comparisons</strong>, not just unit tests on <code>optimise::run</code> in isolation — the
folding logic's correctness depends on the exact instruction sequence
<code>lower()</code> produces, which can silently change as lowering evolves.</li>
</ul>
<h2>10. Implementation Notes</h2>
<ul>
<li><code>compile()</code>'s seven stages execute unconditionally in sequence with no
early-return fast path for, e.g., <code>eoh check</code> skipping codegen — instead,
<code>eoh-cli::cmd_check</code> calls <code>compile()</code> with <code>opt_level: 0</code> and simply
discards the <code>CompileOutput</code>. This trades a small amount of wasted work
(bytecode is emitted even when unused) for pipeline-implementation
simplicity; revisit if compilation performance becomes a bottleneck (see
<a href="https://claude.ai/chat/Performance">Performance</a>).</li>
<li>The resolver (§3) and type checker (§4) are separate passes rather than
combined into one, even though their current implementations are both
fairly small — this separation anticipates the resolver growing into full
scope/import resolution (Roadmap Phase 2) without needing to be
disentangled from type-checking logic at that point.</li>
</ul>
<h2>11. Future Improvements</h2>
<ul>
<li>Extend constant folding to recognize <code>Load</code>/<code>Store</code> round-trips of
constant values, and to perform basic algebraic identities (<code>x + 0.0</code>,
<code>x * 1.0</code>, <code>x * 0.0</code>) — see §6.</li>
<li>Implement full reference resolution in the resolver (§3): currently
declared names are collected but not yet cross-checked against every
<code>Ident</code> use site — this is a known, scoped gap, not an oversight.</li>
<li>Add span-preserving error messages with source-line context (similar to
<code>rustc</code> diagnostics) — currently <code>EohError</code> messages carry only byte
offsets, which are correct but not maximally ergonomic.</li>
</ul>
<hr>
<h2>Footer</h2>
<p><strong>Eye of Horus Wiki</strong> · Page 6 of 20 · <em>Compiler Architecture</em>
Maintained alongside the reference implementation at
<a href="https://github.com/Ciprian-LocalPulse/Eye-of-Horus">github.com/Ciprian-LocalPulse/Eye-of-Horus</a>.
Licensed under Apache-2.0.</p>
<p><strong>Previous:</strong> <a href="https://claude.ai/chat/Spatial-Execution-Model">← Spatial Execution Model</a> · <strong>Next:</strong> <a href="https://claude.ai/chat/Parser-Design">Parser Design →</a></p></body></html><!--EndFragment-->
</body>
</html># Compiler Architecture

> **Navigation:** [[Home](https://claude.ai/chat/Home)](Home) · [[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started) · [[Language Concepts](https://claude.ai/chat/Language-Concepts)](Language-Concepts) · [[Project Architecture](https://claude.ai/chat/Project-Architecture)](Project-Architecture) · [[Spatial Execution Model](https://claude.ai/chat/Spatial-Execution-Model)](Spatial-Execution-Model) · Compiler Architecture · [[Parser Design](https://claude.ai/chat/Parser-Design)](Parser-Design) · [[Abstract Spatial Syntax Tree](https://claude.ai/chat/Abstract-Spatial-Syntax-Tree)](Abstract-Spatial-Syntax-Tree) · [[Intermediate Representation](https://claude.ai/chat/Intermediate-Representation)](Intermediate-Representation) · [[Pulse Engine](https://claude.ai/chat/Pulse-Engine)](Pulse-Engine) · [[Memory Model](https://claude.ai/chat/Memory-Model)](Memory-Model) · [[Coordinate System](https://claude.ai/chat/Coordinate-System)](Coordinate-System) · [[Type System](https://claude.ai/chat/Type-System)](Type-System) · [[Standard Library](https://claude.ai/chat/Standard-Library)](Standard-Library) · [[Repository Structure](https://claude.ai/chat/Repository-Structure)](Repository-Structure) · [[Design Principles](https://claude.ai/chat/Design-Principles)](Design-Principles) · [[Performance](https://claude.ai/chat/Performance)](Performance) · [[Contributing](https://claude.ai/chat/Contributing)](Contributing) · [[FAQ](https://claude.ai/chat/FAQ)](FAQ) · [[Glossary](https://claude.ai/chat/Glossary)](Glossary)

---

## 1. Purpose of this page

This page details the `eoh-compiler` crate: the middle-end and back-end of
the pipeline, responsible for turning a parsed AST into an executable
bytecode image. It covers each pipeline stage's internal design, the
rationale for their ordering, and the diagnostic workflow for tracing a
failure back to its originating stage. For the front-end stages (lexing,
parsing), see [[Parser Design](https://claude.ai/chat/Parser-Design)](Parser-Design). For the bytecode format
itself, see [[Intermediate Representation](https://claude.ai/chat/Intermediate-Representation)](Intermediate-Representation).

## 2. The `compile` entry point

`eoh_compiler::compile(source, file_id, opts) -> EohResult<CompileOutput>`
is the single public entry point most consumers should use — the CLI's
`eoh check`, `eoh build`, and `eoh run` all call it, differing only in what
they do with the result and which `CompileOptions` they pass.

```mermaid
flowchart TD
    A["source: &str"] --> B["Stage 1: lex()\n(eoh-lexer)"]
    B --> C["Vec&lt;Token&gt;"]
    C --> D["Stage 2: parse()\n(eoh-parser)"]
    D --> E["Module (AST)"]
    E --> F["Stage 3: resolver::resolve()"]
    F --> G["Module (resolved)"]
    G --> H["Stage 4: typeck::check()"]
    H --> I["() or EohError::Type"]
    I --> J["Stage 5: lower::lower()"]
    J --> K["Mir"]
    K --> L{"opts.opt_level > 0?"}
    L -->|yes| M["Stage 6: optimise::run()"]
    L -->|no| N["Stage 7: emit::emit()"]
    M --> N
    N --> O["BytecodeImage"]
    O --> P["CompileOutput { module, bytecode }"]

    style A fill:#0f3460,color:#fff
    style P fill:#e94560,color:#fff
```

Each numbered stage below corresponds to a module in
`crates/eoh-compiler/src/`: `resolver.rs`, `typeck.rs`, `lower.rs`,
`optimise.rs`, `emit.rs`, plus the bytecode schema in `bytecode.rs`.

## 3. Stage 3 — Name resolution

`resolver::resolve(module: &Module) -> EohResult<Module>` walks every
top-level item and records declared names (`VERTEX`, `FN`, `LET`,
`SHAPE_*`) into a scope set. Its current implementation is intentionally
minimal — it validates that declarations are collected, and is the
designated extension point for future reference-checking (verifying that
every `Ident` expression resolves to a known declaration).

**Current scope:** module-level only. There is no nested lexical scoping
below function-body level yet — this is a named limitation, tracked as
Roadmap Phase 2, and documented so that contributors do not assume block
scoping exists.

## 4. Stage 4 — Type checking

`typeck::check(module: &Module) -> EohResult<()>` performs **structural**
validation rather than full type inference:

| Check | Rule | Failure mode |
|---|---|---|
| Pulse origin existence | Every `PULSE_HIGGS` origin must name a previously declared `VERTEX` | `EohError::Type("PULSE_HIGGS references undefined vertex '...'")` |
| Shape vertex counts | Enforced via `Shape::validate_vertex_count` (see [[Language Concepts](https://claude.ai/chat/Language-Concepts)](Language-Concepts) §3.4) | `EohError::Geometry(...)` |

This is explicitly **not** a Hindley–Milner-style type system with
inference across function boundaries — see [[Type System](https://claude.ai/chat/Type-System)](Type-System) for
the full, honest account of what is and is not checked today, and why.

## 5. Stage 5 — MIR lowering

`lower::lower(module: &Module) -> EohResult<Mir>` walks the AST and emits a
flat sequence of `Instruction`s (the same enum used by the final bytecode —
see [[Intermediate Representation](https://claude.ai/chat/Intermediate-Representation)](Intermediate-Representation) §2 for why
MIR and bytecode currently share a representation rather than being
distinct IRs).

Lowering is implemented as a recursive-descent walk with an accumulator
(`LowerCtx { out: Vec<Instruction> }`), handling:

- **Declarations** (`VERTEX` → push three coordinate values, then
  `DeclareVertex`; `PULSE_HIGGS` → `EmitPulse`; `LET` → evaluate then
  `Store`).
- **Expressions** (literals → `Push*`; identifiers → `Load`; binary
  operations → evaluate both operands, then the corresponding arithmetic
  instruction; unary negation → the `0.0 - x` desugaring described in §5.1
  below).
- **Statements inside function bodies** (`LET`, `RETURN`, bare
  expressions).

Items with no runtime effect (`ORIGIN`, `EDGE`, `SHAPE_*`, `IMPORT`) are
explicitly no-ops at this stage — see the inline commentary in
`lower.rs::LowerCtx::lower_item` for the rationale per item kind (e.g.,
shape declarations are structural metadata validated at type-check time,
not executable).

### 5.1 Unary negation lowering

Because the lexer never produces a negative numeric literal token (`-1.0`
lexes as `Minus` followed by `Float(1.0)` — see
[[Parser Design](https://claude.ai/chat/Parser-Design)](Parser-Design) §3.1), the parser represents negation as
`UnOp(Neg, inner)`, and the lowering pass desugars this at MIR-generation
time:

```
lower(UnOp(Neg, e)) = PushFloat(0.0); lower(e); Sub
```

This keeps the instruction set free of a dedicated "negate" opcode, at the
cost of one extra instruction per negation — a trade-off resolved in favor
of instruction-set minimality, given that the optimizer (§6) collapses this
pattern back into a single constant when the operand is itself a constant.

## 6. Stage 6 — Optimization

`optimise::run(mir: &mut Mir, level: u8)` applies passes gated by
`opt_level`:

| Level | Pass | Implementation | Example |
|---|---|---|---|
| ≥ 1 | Constant folding | `constant_fold` — scans for `PushFloat(a), PushFloat(b), <op>` windows and collapses them | `PushFloat(0.0), PushFloat(1.0), Sub` becomes `PushFloat(-1.0)` |
| ≥ 2 | Dead-code elimination | `dead_code_elim` — truncates the instruction stream after the first unconditional `Halt`/`Return` | Instructions after an early `RETURN` are dropped |

```mermaid
flowchart LR
    A["Unoptimized MIR"] --> B{"opt_level >= 1?"}
    B -->|yes| C["constant_fold()"]
    B -->|no| E
    C --> D{"opt_level >= 2?"}
    D -->|yes| F["dead_code_elim()"]
    D -->|no| E["Final MIR"]
    F --> E
```

**Current limitations, stated explicitly:** constant folding only
recognizes the exact three-instruction window `PushFloat, PushFloat, <op>`
— it does not fold across `Load`/`Store` boundaries, does not perform
algebraic simplification (e.g. `x * 1.0 -> x`), and does not propagate
constants through variable bindings. These are natural, understood
extensions, not implemented because the current instruction set and test
corpus have not yet demanded them — see §11 Future Improvements.

## 7. Diagnosing pipeline failures

Each compiler stage raises errors through one specific `EohError` variant,
making it possible to identify the failing stage from the error type alone
without needing verbose logging:

| Stage | Error variant | Example message |
|---|---|---|
| Lexing | `EohError::Lex` | "lexer error at byte 42: unexpected character '#'" |
| Parsing | `EohError::Parse` | "parse error at 0:17: expected RParen, got Comma" |
| Type checking | `EohError::Type` | "PULSE_HIGGS references undefined vertex 'X'" |
| Geometry validation | `EohError::Geometry` | "TETRAHEDRON requires exactly 4 vertices, got 3" |
| MIR lowering | `EohError::NotImplemented` | "expression form not yet lowered" |
| Bytecode I/O | `EohError::Io` | (JSON serialization failures during `dump_mir`) |

This directly supports the debugging workflow described in
[[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started) §7: running `eoh check`, then `eoh ast`,
then `eoh run -O0` in sequence isolates which of these stages a given
failure originates from.

## 8. The `CompileOptions` surface

```rust
pub struct CompileOptions {
    pub verbose: bool,            // emit log::debug! at each stage boundary
    pub opt_level: u8,            // 0, 1, or 2 -- see Section 6
    pub dump_mir: Option<String>, // write pretty-printed MIR JSON to this path
}
```

`dump_mir` is particularly useful when debugging the lowering stage (§5) in
isolation: it writes the MIR *before* optimization runs, letting a
contributor compare pre- and post-optimization instruction sequences
directly by diffing the `dump_mir` output against `eoh build`'s final
`.eohbc` output.

## 9. Best Practices

- **When adding a new AST node, update all three of resolver, type
  checker, and lowering pass in the same change**, even if one of them is
  initially a no-op for the new node — an AST node with lowering but no
  type-check coverage (or vice versa) is a common source of confusing
  "parses fine, fails mysteriously later" bugs.
- **Prefer extending `EohError` variants over introducing new ad hoc error
  types.** The uniform error taxonomy in §7 is what makes the CLI's error
  reporting and the planned LSP diagnostics (see
  [[Repository Structure](https://claude.ai/chat/Repository-Structure)](Repository-Structure) §5) consistent — a new
  error type outside this taxonomy breaks that consistency.
- **Write constant-folding test cases as end-to-end `eoh ast`/bytecode
  comparisons**, not just unit tests on `optimise::run` in isolation — the
  folding logic's correctness depends on the exact instruction sequence
  `lower()` produces, which can silently change as lowering evolves.

## 10. Implementation Notes

- `compile()`'s seven stages execute unconditionally in sequence with no
  early-return fast path for, e.g., `eoh check` skipping codegen — instead,
  `eoh-cli::cmd_check` calls `compile()` with `opt_level: 0` and simply
  discards the `CompileOutput`. This trades a small amount of wasted work
  (bytecode is emitted even when unused) for pipeline-implementation
  simplicity; revisit if compilation performance becomes a bottleneck (see
  [[Performance](https://claude.ai/chat/Performance)](Performance)).
- The resolver (§3) and type checker (§4) are separate passes rather than
  combined into one, even though their current implementations are both
  fairly small — this separation anticipates the resolver growing into full
  scope/import resolution (Roadmap Phase 2) without needing to be
  disentangled from type-checking logic at that point.

## 11. Future Improvements

- Extend constant folding to recognize `Load`/`Store` round-trips of
  constant values, and to perform basic algebraic identities (`x + 0.0`,
  `x * 1.0`, `x * 0.0`) — see §6.
- Implement full reference resolution in the resolver (§3): currently
  declared names are collected but not yet cross-checked against every
  `Ident` use site — this is a known, scoped gap, not an oversight.
- Add span-preserving error messages with source-line context (similar to
  `rustc` diagnostics) — currently `EohError` messages carry only byte
  offsets, which are correct but not maximally ergonomic.

---

## Footer

**Eye of Horus Wiki** · Page 6 of 20 · *Compiler Architecture*
Maintained alongside the reference implementation at
[[github.com/Ciprian-LocalPulse/Eye-of-Horus](https://github.com/Ciprian-LocalPulse/Eye-of-Horus)](https://github.com/Ciprian-LocalPulse/Eye-of-Horus).
Licensed under Apache-2.0.

**Previous:** [[← Spatial Execution Model](https://claude.ai/chat/Spatial-Execution-Model)](Spatial-Execution-Model) · **Next:** [[Parser Design →](https://claude.ai/chat/Parser-Design)](Parser-Design)