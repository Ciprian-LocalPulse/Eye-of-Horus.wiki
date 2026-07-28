# Eye of Horus — Wiki

**A geometry-native programming language and pulse-activation computational model**

*Reference documentation for researchers, contributors, and language implementers*

---

> **Navigation:** Home · [Getting Started](Getting-Started) · [Language Concepts](Language-Concepts) · [Project Architecture](Project-Architecture) · [Spatial Execution Model](Spatial-Execution-Model) · [Compiler Architecture](Compiler-Architecture) · [Parser Design](Parser-Design) · [Abstract Spatial Syntax Tree](Abstract-Spatial-Syntax-Tree) · [Intermediate Representation](Intermediate-Representation) · [Pulse Engine](Pulse-Engine) · [Memory Model](Memory-Model) · [Coordinate System](Coordinate-System) · [Type System](Type-System) · [Standard Library](Standard-Library) · [Repository Structure](Repository-Structure) · [Design Principles](Design-Principles) · [Performance](Performance) · [Contributing](Contributing) · [FAQ](FAQ) · [Glossary](Glossary)

---

## 1. What is Eye of Horus?

Eye of Horus is a research-stage programming language in which **spatial
geometry is the primary organizing principle of computation**, rather than a
domain concern layered on top of a conventional linear-memory, program-
counter-driven virtual machine. Values are addressed by their position in
continuous three-dimensional space; execution is not driven solely by a
sequential instruction stream but by simulated **Higgs pulses** — expanding
spherical wavefronts that *activate* geometric shapes as they propagate
outward from a source vertex.

This wiki is the canonical technical reference for the project. It is
written to the same standard of precision as the reference documentation for
mature systems languages and infrastructure projects (Rust, LLVM,
Kubernetes): every claim of "implemented" is checked against the test suite
in the reference implementation; every claim of "planned" or "open question"
is labeled as such; and no page asserts a property of the language that has
not been either proven, tested, or explicitly flagged as unverified.

If you are looking for a narrative introduction to *why* this project
exists and what values govern its development, see the repository's
`VISION.md` and `MANIFESTO.md`. This wiki, by contrast, is technical
reference material: how the system is built, how it works internally, and
how to work on it.

## 2. The central research question

Conventional programming languages inherit the von Neumann model: memory is
a flat, linearly addressable space, and control flow is a program counter
advancing through an instruction stream. This is an engineering choice, not
a law of computation. Eye of Horus investigates a specific, narrower
alternative:

> *What does a small, statically specifiable, compiled language look like
> if every value's storage location is a point in continuous 3-D space, and
> execution is driven by simulated propagating activation rather than by an
> implicit call stack and program counter alone?*

This question is answered empirically, through a working reference
implementation, not through argument alone. See
[Spatial Execution Model](Spatial-Execution-Model) for the formal treatment
of pulse-driven activation, and the project whitepaper
(`whitepaper/eye-of-horus-whitepaper.md`) for the full theoretical
discussion, including the honestly-labeled open problems — most notably,
that **Turing-completeness of the executable core is currently unresolved**
(see [FAQ](FAQ) and [Type System](Type-System)).

## 3. High-level system diagram

The reference implementation is organized as a pipeline: source text flows
through lexing, parsing, resolution, type-checking, lowering, optimization,
and bytecode emission, before being handed to the spatial virtual machine
for execution.

```mermaid
flowchart LR
    subgraph Frontend
        A[".eoh source text"] --> B["Lexer\n(eoh-lexer)"]
        B --> C["Token stream"]
        C --> D["Parser\n(eoh-parser)"]
        D --> E["AST\n(eoh-ast)"]
    end

    subgraph MiddleEnd["Middle end (eoh-compiler)"]
        E --> F["Resolver"]
        F --> G["Type checker"]
        G --> H["MIR lowering"]
        H --> I["Optimizer\n(constant fold, DCE)"]
    end

    subgraph Backend
        I --> J["Bytecode emitter"]
        J --> K["Bytecode image\n(.eohbc)"]
        K --> L["Spatial VM\n(eoh-vm)"]
    end

    L --> M["Spatial field\n(phi-pi addressed store)"]
    L --> N["Activation field\n(live Higgs pulses)"]

    style Frontend fill:#1a1a2e,stroke:#e94560,color:#fff
    style MiddleEnd fill:#16213e,stroke:#0f3460,color:#fff
    style Backend fill:#0f3460,stroke:#533483,color:#fff
```

An ASCII-art equivalent, for environments where Mermaid rendering is
unavailable (terminals, plain-text diffs, some static-site generators):

```text
 .eoh source
      |
      v
  +--------+     +--------+     +-----+
  | Lexer  | --> | Parser | --> | AST |
  +--------+     +--------+     +-----+
                                    |
                                    v
                          +-------------------+
                          |     Resolver      |
                          +-------------------+
                                    |
                                    v
                          +-------------------+
                          |   Type Checker     |
                          +-------------------+
                                    |
                                    v
                          +-------------------+
                          |   MIR Lowering     |
                          +-------------------+
                                    |
                                    v
                          +-------------------+
                          |     Optimizer      |
                          +-------------------+
                                    |
                                    v
                          +-------------------+
                          | Bytecode Emitter   |
                          +-------------------+
                                    |
                                    v
                          +-------------------+
                          |    .eohbc image    |
                          +-------------------+
                                    |
                                    v
                          +-------------------+
                          |   Spatial VM       |
                          | (field + pulses)   |
                          +-------------------+
```

Each stage of this pipeline has its own wiki page with full detail: see
[Parser Design](Parser-Design), [Intermediate Representation](Intermediate-Representation),
[Pulse Engine](Pulse-Engine), and [Memory Model](Memory-Model).

## 4. Implementation status at a glance

This table is the authoritative, continuously-updated summary of what
exists versus what is designed-but-unbuilt. It should match the output of
`eoh status` in the reference implementation; if it does not, that is a
documentation bug — please file an issue.

| Layer | Component | Status | Detail page |
|---|---|---|---|
| Frontend | Lexer | ✅ Implemented, tested | [Parser Design](Parser-Design) |
| Frontend | Parser (core grammar) | ✅ Implemented, tested | [Parser Design](Parser-Design) |
| Frontend | AST | ✅ Implemented | [Abstract Spatial Syntax Tree](Abstract-Spatial-Syntax-Tree) |
| Middle end | Name resolver | ✅ Implemented (structural) | [Compiler Architecture](Compiler-Architecture) |
| Middle end | Type checker | ⚠️ Partial — structural constraints only | [Type System](Type-System) |
| Middle end | MIR lowering | ⚠️ Partial — declarations, arithmetic | [Intermediate Representation](Intermediate-Representation) |
| Middle end | Optimizer | ⚠️ Partial — constant folding, DCE | [Compiler Architecture](Compiler-Architecture) |
| Backend | Bytecode emitter | ✅ Implemented | [Intermediate Representation](Intermediate-Representation) |
| Backend | Spatial VM | ✅ Core instruction set implemented | [Spatial Execution Model](Spatial-Execution-Model) |
| Backend | Pulse engine | ✅ Isotropic pulses implemented | [Pulse Engine](Pulse-Engine) |
| Backend | Directional pulses | 🔲 Planned | [Pulse Engine](Pulse-Engine) |
| Runtime | Spatial field / phi-pi addressing | ✅ Implemented | [Memory Model](Memory-Model), [Coordinate System](Coordinate-System) |
| Language | Control flow (`IF`/`LOOP`) execution | 🔲 Parses only; VM dispatch planned | [Type System](Type-System) |
| Language | Turing-completeness | ❓ Open research question | [FAQ](FAQ) |
| Tooling | Standard library | ⚠️ Partial | [Standard Library](Standard-Library) |
| Tooling | Language Server (LSP) | 🔲 Scaffolded, event loop planned | [Repository Structure](Repository-Structure) |
| Tooling | VS Code extension | ⚠️ Syntax highlighting only | [Repository Structure](Repository-Structure) |

**Legend:** ✅ implemented and tested · ⚠️ partially implemented · 🔲 planned,
not yet implemented · ❓ open research question, not assumed either way.

## 5. Who this wiki is for

- **Newcomers evaluating the project** — start with
  [Getting Started](Getting-Started), then [Language Concepts](Language-Concepts).
- **Contributors implementing a compiler/VM feature** — read
  [Project Architecture](Project-Architecture) and
  [Repository Structure](Repository-Structure) first, then the specific
  subsystem page (e.g. [Parser Design](Parser-Design) if you're extending
  the grammar).
- **Researchers evaluating the theoretical model** — read
  [Spatial Execution Model](Spatial-Execution-Model),
  [Pulse Engine](Pulse-Engine), and the whitepaper's open-problems section.
- **Language designers curious about the type system or memory model** —
  read [Type System](Type-System), [Memory Model](Memory-Model), and
  [Coordinate System](Coordinate-System).

## 6. Documentation philosophy

Every page in this wiki follows the same discipline, inherited from the
project's `DESIGN_PRINCIPLES.md`:

1. **Status is explicit.** Every described feature is labeled implemented,
   partial, planned, or open question — never left ambiguous.
2. **Claims are checkable.** Wherever a page states that something is
   "tested," that claim can be verified by running
   `cargo test --workspace` against the reference implementation and
   locating the relevant test module.
3. **Diagrams are illustrative, not decorative.** Every Mermaid or ASCII
   diagram in this wiki corresponds to an actual data structure or control
   flow in the reference implementation, not an aspirational sketch of a
   system that does not yet exist — unless explicitly marked "conceptual /
   planned."
4. **Cross-linking is mandatory.** Every page links forward to the pages
   that go deeper on a concept it only introduces, and back to pages that
   provide necessary background — this page's navigation bar above is the
   root of that link graph.

## 7. Best Practices for reading this wiki

- Read pages in dependency order where possible: [Language Concepts](Language-Concepts)
  before [Type System](Type-System); [Parser Design](Parser-Design) before
  [Abstract Spatial Syntax Tree](Abstract-Spatial-Syntax-Tree) before
  [Intermediate Representation](Intermediate-Representation).
- Treat every code example as runnable against the current reference
  implementation unless the page states otherwise. If an example does not
  run as shown, that is a bug in either the example or the implementation —
  please report it.
- Cross-check any claim about theoretical properties (complexity class,
  soundness, termination) against the explicit "Open Problems" or
  "Implementation Notes" subsection on the relevant page — this wiki does
  not bury caveats in prose; they are called out structurally.

## 8. Implementation Notes

This wiki is maintained as versioned Markdown alongside the reference
implementation's source tree, not as an independently-editable GitHub Wiki
disconnected from code review. Changes to this wiki that describe new
behavior should be submitted in the same pull request as the implementation
change they describe, per the review discipline in [Contributing](Contributing).

## 9. Future Improvements

- Auto-generate the implementation-status table in Section 4 directly from
  `eoh status` output via CI, eliminating the possibility of documentation
  drift between this page and the actual `eoh-cli` implementation.
- Add a rendered, interactive version of the Section 3 pipeline diagram
  that highlights the specific crate and source file responsible for each
  stage, linked directly to GitHub's source browser.
- Provide a "reading path" quiz or checklist at the end of this page to
  help newcomers confirm they have the background needed for
  [Contributing](Contributing).

---

## Footer

**Eye of Horus Wiki** · Page 1 of 20 · *Home*
Maintained alongside the reference implementation at
[github.com/Ciprian-LocalPulse/Eye-of-Horus](https://github.com/Ciprian-LocalPulse/Eye-of-Horus).
Licensed under Apache-2.0. Corrections and improvements welcome via pull
request — see [Contributing](Contributing).

**Next:** [Getting Started →](Getting-Started)
