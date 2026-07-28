<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Project Architecture</h1>
<blockquote>
<p><strong>Navigation:</strong> <a href="https://claude.ai/chat/Home">Home</a> · <a href="https://claude.ai/chat/Getting-Started">Getting Started</a> · <a href="https://claude.ai/chat/Language-Concepts">Language Concepts</a> · Project Architecture · <a href="https://claude.ai/chat/Spatial-Execution-Model">Spatial Execution Model</a> · <a href="https://claude.ai/chat/Compiler-Architecture">Compiler Architecture</a> · <a href="https://claude.ai/chat/Parser-Design">Parser Design</a> · <a href="https://claude.ai/chat/Abstract-Spatial-Syntax-Tree">Abstract Spatial Syntax Tree</a> · <a href="https://claude.ai/chat/Intermediate-Representation">Intermediate Representation</a> · <a href="https://claude.ai/chat/Pulse-Engine">Pulse Engine</a> · <a href="https://claude.ai/chat/Memory-Model">Memory Model</a> · <a href="https://claude.ai/chat/Coordinate-System">Coordinate System</a> · <a href="https://claude.ai/chat/Type-System">Type System</a> · <a href="https://claude.ai/chat/Standard-Library">Standard Library</a> · <a href="https://claude.ai/chat/Repository-Structure">Repository Structure</a> · <a href="https://claude.ai/chat/Design-Principles">Design Principles</a> · <a href="https://claude.ai/chat/Performance">Performance</a> · <a href="https://claude.ai/chat/Contributing">Contributing</a> · <a href="https://claude.ai/chat/FAQ">FAQ</a> · <a href="https://claude.ai/chat/Glossary">Glossary</a></p>
</blockquote>
<hr>
<h2>1. Purpose of this page</h2>
<p>This page describes the system-level architecture of the Eye of Horus
reference implementation: how its nine Rust crates depend on one another,
what boundary each crate enforces, and why the pipeline is decomposed the
way it is. Where <a href="https://claude.ai/chat/Language-Concepts">Language Concepts</a> explained the
<em>language</em> from a user's perspective, this page explains the
<em>implementation</em> from a systems-engineering perspective — the audience is
contributors and researchers who need to know where a given piece of
behavior lives before they can change or extend it.</p>
<h2>2. Design goals behind the architecture</h2>
<p>Four goals shaped the crate decomposition, in priority order:</p>
<ol>
<li><strong>Independent testability.</strong> Every crate should be unit-testable in
isolation, without needing to spin up the full pipeline. This is why
<code>eoh-core</code> (geometry primitives) has no dependency on <code>eoh-lexer</code>, and
<code>eoh-lexer</code> has no dependency on <code>eoh-parser</code> — each layer's correctness
can be verified without its consumers existing yet.</li>
<li><strong>Layer separation matching compiler theory, not convenience.</strong> The
crate boundaries mirror the classical compiler pipeline (lexical
analysis → syntax analysis → semantic analysis → IR lowering →
optimization → code generation) rather than being organized around,
say, "everything the CLI needs" as a single crate. This makes the
codebase legible to anyone with general compiler-construction
background, independent of Eye of Horus specifics.</li>
<li><strong>No <code>unsafe</code> code, anywhere.</strong> Every crate declares
<code>#![deny(unsafe_code)]</code>. This is an architectural constraint, not a
style preference: it means memory-safety bugs in this codebase are, by
construction, impossible without deliberately circumventing a compiler
lint — see <a href="https://claude.ai/chat/Design-Principles">Design Principles</a> §3.</li>
<li><strong>Documentation is not optional.</strong> Every crate declares
<code>#![deny(missing_docs)]</code>. A public item without a doc comment is a
compile error, not a linter warning. This architectural choice trades
contributor friction (you cannot add an undocumented public field) for
a codebase where <code>cargo doc</code> output is always complete, never a stub.</li>
</ol>
<h2>3. The nine-crate workspace</h2>
<pre><code class="language-mermaid">graph BT
    core["eoh-core\nGeometry primitives,\ncoordinates, pulses, errors"]

    lexer["eoh-lexer\nTokenizer"]
    ast["eoh-ast\nAST node definitions"]
    parser["eoh-parser\nRecursive-descent parser"]

    compiler["eoh-compiler\nResolver, type-checker,\nMIR, optimizer, emitter"]
    vm["eoh-vm\nSpatial virtual machine"]
    stdlib["eoh-stdlib\nBuilt-in functions"]

    lsp["eoh-lsp\nLanguage server\n(scaffolded)"]
    cli["eoh-cli\n'eoh' command-line tool"]

    lexer --&gt; core
    ast --&gt; core
    parser --&gt; core
    parser --&gt; lexer
    parser --&gt; ast

    compiler --&gt; core
    compiler --&gt; ast
    compiler --&gt; lexer
    compiler --&gt; parser

    vm --&gt; core
    vm --&gt; compiler

    stdlib --&gt; core
    stdlib --&gt; vm

    lsp --&gt; core
    lsp --&gt; lexer
    lsp --&gt; parser
    lsp --&gt; compiler

    cli --&gt; core
    cli --&gt; lexer
    cli --&gt; parser
    cli --&gt; compiler
    cli --&gt; vm

    style core fill:#533483,stroke:#fff,color:#fff
    style cli fill:#e94560,stroke:#fff,color:#fff
</code></pre>
<p>ASCII dependency summary (arrows read "depends on"):</p>
<pre><code class="language-text">eoh-cli    --&gt; eoh-core, eoh-lexer, eoh-parser, eoh-compiler, eoh-vm
eoh-lsp    --&gt; eoh-core, eoh-lexer, eoh-parser, eoh-compiler
eoh-vm     --&gt; eoh-core, eoh-compiler
eoh-stdlib --&gt; eoh-core, eoh-vm
eoh-compiler --&gt; eoh-core, eoh-ast, eoh-lexer, eoh-parser
eoh-parser --&gt; eoh-core, eoh-lexer, eoh-ast
eoh-ast    --&gt; eoh-core
eoh-lexer  --&gt; eoh-core
eoh-core   --&gt; (no internal dependencies — the foundation)
</code></pre>
<p>Note that <code>eoh-core</code> has <strong>zero dependencies on any other crate in this
workspace</strong>. This is deliberate: it is the shared vocabulary (coordinates,
errors, pulses, spatial fields) that every other layer builds on, and a
dependency cycle back into it from a higher layer would indicate a layering
violation.</p>
<h2>4. Crate-by-crate responsibility</h2>

Crate | Responsibility | Depends on | Detail page
-- | -- | -- | --
eoh-core | Coord3D, PhiPiAddress, Pulse, ActivationField, SpatialField<V>, EohError | (none) | Coordinate System, Memory Model, Pulse Engine
eoh-lexer | Hand-written tokenizer; no parser-generator dependency | eoh-core | Parser Design §2
eoh-ast | serde-serializable AST node definitions | eoh-core | Abstract Spatial Syntax Tree
eoh-parser | Recursive-descent parser, precedence-climbing expression parser | eoh-core, eoh-lexer, eoh-ast | Parser Design
eoh-compiler | Resolver → type-checker → MIR lowering → optimizer → bytecode emitter | eoh-core, eoh-ast, eoh-lexer, eoh-parser | Compiler Architecture, Intermediate Representation
eoh-vm | Stack-based bytecode interpreter over the spatial field | eoh-core, eoh-compiler | Spatial Execution Model
eoh-stdlib | Geometry, math, and spatial-query built-in functions | eoh-core, eoh-vm | Standard Library
eoh-lsp | Language Server Protocol implementation (scaffolded) | eoh-core, eoh-lexer, eoh-parser, eoh-compiler | Repository Structure §5
eoh-cli | The eoh command-line tool | all of the above except eoh-lsp's event loop | Getting Started §6


<h2>8. Where the architecture is intentionally incomplete</h2>
<p>In the spirit of the project's documentation discipline (see
<a href="https://claude.ai/chat/Design-Principles">Design Principles</a> §1), it is worth stating plainly
where this architecture has known gaps rather than presenting it as a
finished system:</p>
<ul>
<li><strong>No shared IR crate between <code>eoh-compiler</code>'s MIR and <code>eoh-vm</code>'s
bytecode</strong>, as discussed in §5 — currently the same crate owns both, which
is adequate for a single backend target but would need revisiting for a
second one.</li>
<li><strong><code>eoh-lsp</code> has no wired event loop</strong> — the crate exists, with
<code>capabilities</code>, <code>diagnostics</code>, and <code>handlers</code> modules scaffolded and
unit-testable in isolation, but <code>LspServer::run()</code> currently calls
<code>todo!()</code>. See <a href="https://claude.ai/chat/Repository-Structure">Repository Structure</a> §5 and the
project roadmap, Phase 3.</li>
<li><strong>No plugin or extension architecture</strong> exists for adding new shape
kinds or built-in functions without modifying <code>eoh-core</code> and
<code>eoh-stdlib</code> directly. This is a deliberate simplicity choice for a
pre-alpha language with a still-changing core grammar — see
<a href="https://claude.ai/chat/Design-Principles">Design Principles</a> §5 on premature extensibility.</li>
</ul>
<h2>9. Best Practices</h2>
<ul>
<li><strong>When adding a new crate-spanning feature, start from <code>eoh-core</code>.</strong> If
your feature needs a new fundamental type (e.g., a new geometric
primitive), define it in <code>eoh-core</code> first, with its own unit tests, before
touching any consuming crate — this keeps the dependency graph in §3
acyclic by construction.</li>
<li><strong>Never introduce a dependency arrow against the grain of §3's diagram.</strong>
If you find yourself wanting <code>eoh-core</code> to depend on <code>eoh-parser</code> (for
example), that is a strong signal the functionality belongs in a
different crate, or that the diagram itself needs an RFC-discussed
revision.</li>
<li><strong>Treat crate boundaries as API boundaries</strong>, not just file-organization
conveniences — public items in each crate should be designed as if an
external consumer (e.g., a future third-party tool) might depend on them
directly.</li>
</ul>
<h2>10. Implementation Notes</h2>
<ul>
<li>The full crate dependency graph in §3 can be regenerated and verified
directly via <code>cargo tree --workspace</code>, which will match the diagram
above exactly — if it doesn't, the diagram is stale and should be
treated as a documentation bug.</li>
<li>Workspace-level dependency version pinning (§7) is defined once in the
root <code>Cargo.toml</code>'s <code>[workspace.dependencies]</code> table and referenced via
<code>{ workspace = true }</code> in every crate's own <code>Cargo.toml</code> — this is
standard Cargo workspace practice, not an Eye-of-Horus-specific
convention.</li>
</ul>
<h2>11. Future Improvements</h2>
<ul>
<li>Extract a shared <code>eoh-bytecode</code> crate if/when a second bytecode consumer
(e.g., a native-code backend) is added — see §5.</li>
<li>Wire the <code>eoh-lsp</code> event loop and add it to the dependency graph as a
fully realized consumer, per Roadmap Phase 3.</li>
<li>Consider a <code>cargo-deny</code>-style CI check that fails the build if the
dependency graph diverges from the documented architecture in this page,
closing the loop between documentation and enforcement.</li>
</ul>
<hr>
<h2>Footer</h2>
<p><strong>Eye of Horus Wiki</strong> · Page 4 of 20 · <em>Project Architecture</em>
Maintained alongside the reference implementation at
<a href="https://github.com/Ciprian-LocalPulse/Eye-of-Horus">github.com/Ciprian-LocalPulse/Eye-of-Horus</a>.
Licensed under Apache-2.0.</p>
<p><strong>Previous:</strong> <a href="https://claude.ai/chat/Language-Concepts">← Language Concepts</a> · <strong>Next:</strong> <a href="https://claude.ai/chat/Spatial-Execution-Model">Spatial Execution Model →</a></p></body></html><!--EndFragment-->
</body>
</html># Project Architecture

> **Navigation:** [[Home](https://claude.ai/chat/Home)](Home) · [[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started) · [[Language Concepts](https://claude.ai/chat/Language-Concepts)](Language-Concepts) · Project Architecture · [[Spatial Execution Model](https://claude.ai/chat/Spatial-Execution-Model)](Spatial-Execution-Model) · [[Compiler Architecture](https://claude.ai/chat/Compiler-Architecture)](Compiler-Architecture) · [[Parser Design](https://claude.ai/chat/Parser-Design)](Parser-Design) · [[Abstract Spatial Syntax Tree](https://claude.ai/chat/Abstract-Spatial-Syntax-Tree)](Abstract-Spatial-Syntax-Tree) · [[Intermediate Representation](https://claude.ai/chat/Intermediate-Representation)](Intermediate-Representation) · [[Pulse Engine](https://claude.ai/chat/Pulse-Engine)](Pulse-Engine) · [[Memory Model](https://claude.ai/chat/Memory-Model)](Memory-Model) · [[Coordinate System](https://claude.ai/chat/Coordinate-System)](Coordinate-System) · [[Type System](https://claude.ai/chat/Type-System)](Type-System) · [[Standard Library](https://claude.ai/chat/Standard-Library)](Standard-Library) · [[Repository Structure](https://claude.ai/chat/Repository-Structure)](Repository-Structure) · [[Design Principles](https://claude.ai/chat/Design-Principles)](Design-Principles) · [[Performance](https://claude.ai/chat/Performance)](Performance) · [[Contributing](https://claude.ai/chat/Contributing)](Contributing) · [[FAQ](https://claude.ai/chat/FAQ)](FAQ) · [[Glossary](https://claude.ai/chat/Glossary)](Glossary)

---

## 1. Purpose of this page

This page describes the system-level architecture of the Eye of Horus
reference implementation: how its nine Rust crates depend on one another,
what boundary each crate enforces, and why the pipeline is decomposed the
way it is. Where [[Language Concepts](https://claude.ai/chat/Language-Concepts)](Language-Concepts) explained the
*language* from a user's perspective, this page explains the
*implementation* from a systems-engineering perspective — the audience is
contributors and researchers who need to know where a given piece of
behavior lives before they can change or extend it.

## 2. Design goals behind the architecture

Four goals shaped the crate decomposition, in priority order:

1. **Independent testability.** Every crate should be unit-testable in
   isolation, without needing to spin up the full pipeline. This is why
   `eoh-core` (geometry primitives) has no dependency on `eoh-lexer`, and
   `eoh-lexer` has no dependency on `eoh-parser` — each layer's correctness
   can be verified without its consumers existing yet.
2. **Layer separation matching compiler theory, not convenience.** The
   crate boundaries mirror the classical compiler pipeline (lexical
   analysis → syntax analysis → semantic analysis → IR lowering →
   optimization → code generation) rather than being organized around,
   say, "everything the CLI needs" as a single crate. This makes the
   codebase legible to anyone with general compiler-construction
   background, independent of Eye of Horus specifics.
3. **No `unsafe` code, anywhere.** Every crate declares
   `#![deny(unsafe_code)]`. This is an architectural constraint, not a
   style preference: it means memory-safety bugs in this codebase are, by
   construction, impossible without deliberately circumventing a compiler
   lint — see [[Design Principles](https://claude.ai/chat/Design-Principles)](Design-Principles) §3.
4. **Documentation is not optional.** Every crate declares
   `#![deny(missing_docs)]`. A public item without a doc comment is a
   compile error, not a linter warning. This architectural choice trades
   contributor friction (you cannot add an undocumented public field) for
   a codebase where `cargo doc` output is always complete, never a stub.

## 3. The nine-crate workspace

```mermaid
graph BT
    core["eoh-core\nGeometry primitives,\ncoordinates, pulses, errors"]

    lexer["eoh-lexer\nTokenizer"]
    ast["eoh-ast\nAST node definitions"]
    parser["eoh-parser\nRecursive-descent parser"]

    compiler["eoh-compiler\nResolver, type-checker,\nMIR, optimizer, emitter"]
    vm["eoh-vm\nSpatial virtual machine"]
    stdlib["eoh-stdlib\nBuilt-in functions"]

    lsp["eoh-lsp\nLanguage server\n(scaffolded)"]
    cli["eoh-cli\n'eoh' command-line tool"]

    lexer --> core
    ast --> core
    parser --> core
    parser --> lexer
    parser --> ast

    compiler --> core
    compiler --> ast
    compiler --> lexer
    compiler --> parser

    vm --> core
    vm --> compiler

    stdlib --> core
    stdlib --> vm

    lsp --> core
    lsp --> lexer
    lsp --> parser
    lsp --> compiler

    cli --> core
    cli --> lexer
    cli --> parser
    cli --> compiler
    cli --> vm

    style core fill:#533483,stroke:#fff,color:#fff
    style cli fill:#e94560,stroke:#fff,color:#fff
```

ASCII dependency summary (arrows read "depends on"):

```text
eoh-cli    --> eoh-core, eoh-lexer, eoh-parser, eoh-compiler, eoh-vm
eoh-lsp    --> eoh-core, eoh-lexer, eoh-parser, eoh-compiler
eoh-vm     --> eoh-core, eoh-compiler
eoh-stdlib --> eoh-core, eoh-vm
eoh-compiler --> eoh-core, eoh-ast, eoh-lexer, eoh-parser
eoh-parser --> eoh-core, eoh-lexer, eoh-ast
eoh-ast    --> eoh-core
eoh-lexer  --> eoh-core
eoh-core   --> (no internal dependencies — the foundation)
```

Note that `eoh-core` has **zero dependencies on any other crate in this
workspace**. This is deliberate: it is the shared vocabulary (coordinates,
errors, pulses, spatial fields) that every other layer builds on, and a
dependency cycle back into it from a higher layer would indicate a layering
violation.

## 4. Crate-by-crate responsibility

| Crate | Responsibility | Depends on | Detail page |
|---|---|---|---|
| `eoh-core` | `Coord3D`, `PhiPiAddress`, `Pulse`, `ActivationField`, `SpatialField<V>`, `EohError` | *(none)* | [[Coordinate System](https://claude.ai/chat/Coordinate-System)](Coordinate-System), [[Memory Model](https://claude.ai/chat/Memory-Model)](Memory-Model), [[Pulse Engine](https://claude.ai/chat/Pulse-Engine)](Pulse-Engine) |
| `eoh-lexer` | Hand-written tokenizer; no parser-generator dependency | `eoh-core` | [[Parser Design](https://claude.ai/chat/Parser-Design)](Parser-Design) §2 |
| `eoh-ast` | `serde`-serializable AST node definitions | `eoh-core` | [[Abstract Spatial Syntax Tree](https://claude.ai/chat/Abstract-Spatial-Syntax-Tree)](Abstract-Spatial-Syntax-Tree) |
| `eoh-parser` | Recursive-descent parser, precedence-climbing expression parser | `eoh-core`, `eoh-lexer`, `eoh-ast` | [[Parser Design](https://claude.ai/chat/Parser-Design)](Parser-Design) |
| `eoh-compiler` | Resolver → type-checker → MIR lowering → optimizer → bytecode emitter | `eoh-core`, `eoh-ast`, `eoh-lexer`, `eoh-parser` | [[Compiler Architecture](https://claude.ai/chat/Compiler-Architecture)](Compiler-Architecture), [[Intermediate Representation](https://claude.ai/chat/Intermediate-Representation)](Intermediate-Representation) |
| `eoh-vm` | Stack-based bytecode interpreter over the spatial field | `eoh-core`, `eoh-compiler` | [[Spatial Execution Model](https://claude.ai/chat/Spatial-Execution-Model)](Spatial-Execution-Model) |
| `eoh-stdlib` | Geometry, math, and spatial-query built-in functions | `eoh-core`, `eoh-vm` | [[Standard Library](https://claude.ai/chat/Standard-Library)](Standard-Library) |
| `eoh-lsp` | Language Server Protocol implementation (scaffolded) | `eoh-core`, `eoh-lexer`, `eoh-parser`, `eoh-compiler` | [[Repository Structure](https://claude.ai/chat/Repository-Structure)](Repository-Structure) §5 |
| `eoh-cli` | The `eoh` command-line tool | all of the above except `eoh-lsp`'s event loop | [[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started) §6 |

## 5. Why `eoh-vm` depends on `eoh-compiler` rather than the reverse

A design choice worth explaining explicitly: `eoh-vm` depends on
`eoh-compiler` (specifically, on `eoh_compiler::bytecode::{BytecodeImage,
Instruction}`), rather than the two crates sharing a bytecode-format crate
independent of both, or the compiler depending on the VM's instruction
definitions.

**Rationale:** the bytecode format is conceptually an *output artifact* of
compilation — it is the compiler's business to define its own target
format, and the VM's business to consume that format. This mirrors how,
e.g., an assembler defines an object-file format and a linker/loader
consumes it, rather than the reverse. The alternative (a third,
format-only crate) was considered and rejected for v0.1 as premature
abstraction — see [[RFC 0001](https://github.com/Ciprian-LocalPulse/Eye-of-Horus/blob/main/rfcs/0001-phi-pi-addressing.md)](https://github.com/Ciprian-LocalPulse/Eye-of-Horus/blob/main/rfcs/0001-phi-pi-addressing.md)
for the project's general stance on deferring abstraction until a second
concrete use case justifies it. If a second bytecode consumer emerges
(e.g., an ahead-of-time native-code backend), extracting a shared
`eoh-bytecode` crate becomes the natural refactor — tracked as a Future
Improvement below.

## 6. Data flow through the workspace, end to end

```mermaid
sequenceDiagram
    participant U as User (.eoh file)
    participant CLI as eoh-cli
    participant Lex as eoh-lexer
    participant Par as eoh-parser
    participant Comp as eoh-compiler
    participant VM as eoh-vm

    U->>CLI: eoh run program.eoh
    CLI->>Lex: lex(source, file_id)
    Lex-->>CLI: Vec<Token>
    CLI->>Par: parse(tokens, file_id)
    Par-->>CLI: Module (AST)
    CLI->>Comp: compile(source, file_id, opts)
    Comp->>Comp: resolve() -> Module
    Comp->>Comp: typeck::check()
    Comp->>Comp: lower() -> Mir
    Comp->>Comp: optimise::run()
    Comp->>Comp: emit() -> BytecodeImage
    Comp-->>CLI: CompileOutput
    CLI->>VM: run(bytecode, VmConfig)
    VM->>VM: execute() [dispatch loop]
    VM-->>CLI: VmState
    CLI-->>U: "✓ executed in N ticks, ..."
```

Note that `eoh-cli`'s `cmd_run` actually calls `eoh_compiler::compile`
directly (which internally performs lex + parse + resolve + typecheck +
lower + optimize + emit as a single pipeline call), rather than manually
orchestrating each library separately — the diagram above shows the
*logical* sequence of stages, which is spread across `compile()`'s
internal implementation as described in
[[Compiler Architecture](https://claude.ai/chat/Compiler-Architecture)](Compiler-Architecture) §2.

## 7. Workspace-level engineering conventions

These conventions apply uniformly across all nine crates and are enforced
either by the Rust compiler directly or by workspace-level `Cargo.toml`
settings:

| Convention | Enforcement mechanism | Rationale |
|---|---|---|
| No `unsafe` code | `#![deny(unsafe_code)]` per crate | See §2.3 above |
| No undocumented public items | `#![deny(missing_docs)]` per crate | See §2.4 above |
| Shared dependency versions | `[workspace.dependencies]` in root `Cargo.toml` | Prevents version drift between crates (e.g. two different `serde` versions) |
| Consistent error handling | `EohError` (from `eoh-core`) used throughout, not ad hoc `String` errors or panics | Enables uniform diagnostic reporting in the CLI and future LSP |
| Release profile tuning | `lto = true`, `codegen-units = 1`, `strip = "symbols"` in `[profile.release]` | Optimized binary size/speed for the `eoh` CLI distribution, once performance work begins — see [[Performance](https://claude.ai/chat/Performance)](Performance) |

## 8. Where the architecture is intentionally incomplete

In the spirit of the project's documentation discipline (see
[[Design Principles](https://claude.ai/chat/Design-Principles)](Design-Principles) §1), it is worth stating plainly
where this architecture has known gaps rather than presenting it as a
finished system:

- **No shared IR crate between `eoh-compiler`'s MIR and `eoh-vm`'s
  bytecode**, as discussed in §5 — currently the same crate owns both, which
  is adequate for a single backend target but would need revisiting for a
  second one.
- **`eoh-lsp` has no wired event loop** — the crate exists, with
  `capabilities`, `diagnostics`, and `handlers` modules scaffolded and
  unit-testable in isolation, but `LspServer::run()` currently calls
  `todo!()`. See [[Repository Structure](https://claude.ai/chat/Repository-Structure)](Repository-Structure) §5 and the
  project roadmap, Phase 3.
- **No plugin or extension architecture** exists for adding new shape
  kinds or built-in functions without modifying `eoh-core` and
  `eoh-stdlib` directly. This is a deliberate simplicity choice for a
  pre-alpha language with a still-changing core grammar — see
  [[Design Principles](https://claude.ai/chat/Design-Principles)](Design-Principles) §5 on premature extensibility.

## 9. Best Practices

- **When adding a new crate-spanning feature, start from `eoh-core`.** If
  your feature needs a new fundamental type (e.g., a new geometric
  primitive), define it in `eoh-core` first, with its own unit tests, before
  touching any consuming crate — this keeps the dependency graph in §3
  acyclic by construction.
- **Never introduce a dependency arrow against the grain of §3's diagram.**
  If you find yourself wanting `eoh-core` to depend on `eoh-parser` (for
  example), that is a strong signal the functionality belongs in a
  different crate, or that the diagram itself needs an RFC-discussed
  revision.
- **Treat crate boundaries as API boundaries**, not just file-organization
  conveniences — public items in each crate should be designed as if an
  external consumer (e.g., a future third-party tool) might depend on them
  directly.

## 10. Implementation Notes

- The full crate dependency graph in §3 can be regenerated and verified
  directly via `cargo tree --workspace`, which will match the diagram
  above exactly — if it doesn't, the diagram is stale and should be
  treated as a documentation bug.
- Workspace-level dependency version pinning (§7) is defined once in the
  root `Cargo.toml`'s `[workspace.dependencies]` table and referenced via
  `{ workspace = true }` in every crate's own `Cargo.toml` — this is
  standard Cargo workspace practice, not an Eye-of-Horus-specific
  convention.

## 11. Future Improvements

- Extract a shared `eoh-bytecode` crate if/when a second bytecode consumer
  (e.g., a native-code backend) is added — see §5.
- Wire the `eoh-lsp` event loop and add it to the dependency graph as a
  fully realized consumer, per Roadmap Phase 3.
- Consider a `cargo-deny`-style CI check that fails the build if the
  dependency graph diverges from the documented architecture in this page,
  closing the loop between documentation and enforcement.

---

## Footer

**Eye of Horus Wiki** · Page 4 of 20 · *Project Architecture*
Maintained alongside the reference implementation at
[[github.com/Ciprian-LocalPulse/Eye-of-Horus](https://github.com/Ciprian-LocalPulse/Eye-of-Horus)](https://github.com/Ciprian-LocalPulse/Eye-of-Horus).
Licensed under Apache-2.0.

**Previous:** [[← Language Concepts](https://claude.ai/chat/Language-Concepts)](Language-Concepts) · **Next:** [[Spatial Execution Model →](https://claude.ai/chat/Spatial-Execution-Model)](Spatial-Execution-Model)