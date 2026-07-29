# Glossary


## 1. Purpose of this page

This page defines every term of art used across this wiki in one place,
alphabetically, each entry cross-linked to the page(s) where the concept is
treated in full depth. Use this page as a quick lookup when a term appears
unfamiliar mid-read on another page, rather than as a page meant to be read
front to back.

## 2. Terms A–E

**Activation** — The event of a spatial point (and, by extension, any
shape containing it) coming within a pulse's expanding wavefront radius.
See [Language Concepts](Language-Concepts) §3.6, formalized in
[Spatial Execution Model](Spatial-Execution-Model) §3.

**Activation Field** (`ActivationField`) — The set of all live pulses in a
VM run; a point is active under the field if any member pulse activates
it (logical union, no interference modeling). See
[Pulse Engine](Pulse-Engine) §7.

**AST (Abstract Syntax Tree)** — See **Abstract Spatial Syntax Tree**
below; in Eye of Horus the two terms refer to the same structure, the
latter emphasizing its geometry-dominated node vocabulary.

**Abstract Spatial Syntax Tree** — The tree structure produced by parsing,
rooted at `Module`, defined in `eoh-ast`. Full treatment:
[Abstract Spatial Syntax Tree](Abstract-Spatial-Syntax-Tree).

**Bytecode Image** (`BytecodeImage`) — The final, versioned, serialized
output of compilation: an instruction sequence plus a string pool, source
path, and schema version. See
[Intermediate Representation](Intermediate-Representation) §4.

**Dead-code elimination (DCE)** — An optimizer pass (level ≥ 2) that
truncates instructions following an unconditional `Halt`/`Return`. See
[Compiler Architecture](Compiler-Architecture) §6.

**EBNF** — Extended Backus–Naur Form, the notation used for Eye of
Horus's formal grammar in `spec/LANGUAGE_SPEC.md`, elaborated informally
throughout [Parser Design](Parser-Design).

**Edge** (`EDGE`) — A directed, named connection between two vertices,
currently structural metadata rather than an execution-affecting
construct. See [Language Concepts](Language-Concepts) §3.3.

**`EohError`** — The unified error enum (`Geometry`, `Lex`, `Parse`,
`Type`, `Runtime`, `Io`, `NotImplemented`) used throughout the toolchain.
See [Design Principles](Design-Principles) §6,
[Compiler Architecture](Compiler-Architecture) §7.

## 3. Terms F–L

**Field** — Short for **Spatial Field**; see below.

**Higgs Pulse** — See **Pulse** below; "Higgs" is a physics-metaphor
qualifier, explicitly not a physical-modeling claim. See
[Pulse Engine](Pulse-Engine) §1.

**Lattice** — The discrete integer grid (`PhiPiAddress` space, `ℤ³`) that
continuous coordinates are quantized onto. See
[Coordinate System](Coordinate-System) §4–5.

**Lexer** — The tokenizer (`eoh-lexer`), converting source text into a
`Token` stream. See [Parser Design](Parser-Design) §2.

**LL(1)** — A parsing-theory term describing a grammar parseable with one
token of lookahead at every decision point; Eye of Horus's grammar is
designed to remain (almost entirely) LL(1) — see
[Parser Design](Parser-Design) §5 for the one documented exception.

## 4. Terms M–P

**MIR (Mid-level Intermediate Representation)** — The flat instruction
sequence produced by AST lowering, prior to bytecode emission; currently
structurally identical to the final bytecode instruction type. See
[Intermediate Representation](Intermediate-Representation) §2,
[Compiler Architecture](Compiler-Architecture) §5.

**Monotonicity (of activation)** — The proven property that once a point
is activated by a pulse, it remains activated for all later simulation
ticks (given non-negative pulse velocity). See
[Spatial Execution Model](Spatial-Execution-Model) §3.1,
[Pulse Engine](Pulse-Engine) §5.

**Operand Stack** — The VM's short-lived stack used only for evaluating
expressions mid-instruction; distinct from, and much smaller in role than,
the spatial field. See [Memory Model](Memory-Model) §2.

**Origin** (`ORIGIN`) — A module-level declaration establishing the
coordinate reference point. See [Language Concepts](Language-Concepts) §3.1.

**Phi-Pi Address** (`PhiPiAddress`) — A quantized, three-integer lattice
coordinate derived from a continuous `Coord3D` via the addressing function
`α`. See [Coordinate System](Coordinate-System) §2–4.

**Phi-Pi Addressing / Quantization** — The deterministic mapping from
continuous 3-D coordinates to discrete lattice addresses, using quantum
`q = φ/π`. Explicitly **not** a cryptographic scheme. See
[Coordinate System](Coordinate-System) §3–4,
[Memory Model](Memory-Model) §1.

**Precedence climbing** — The recursive-descent technique used to parse
arithmetic expressions with correct operator precedence and associativity.
See [Parser Design](Parser-Design) §3.2.

**Pulse** (`Pulse`, `PULSE_HIGGS`) — An expanding spherical activation
wavefront originating at a named vertex, propagating at a configured
velocity. See [Language Concepts](Language-Concepts) §3.5,
[Pulse Engine](Pulse-Engine).

**`PulseVector`** — A directional-bias data type for pulses; fully
implemented but not yet exercised by pulse emission (which is always
isotropic in the current VM). See [Pulse Engine](Pulse-Engine) §6.

## 5. Terms Q–S

**Quantum (addressing)** — The lattice cell size, `q = φ/π ≈ 0.515`,
determining phi-pi quantization granularity. See
[Coordinate System](Coordinate-System) §4.

**Radius function** — `radius(p,t) = max(0, t-birth) · velocity`, the
closed-form wavefront-size formula for a pulse at a given tick. See
[Pulse Engine](Pulse-Engine) §3, [Spatial Execution Model](Spatial-Execution-Model) §3.

**Resolver** — The compiler stage collecting declared names into scope
(currently structural, not full reference-checking). See
[Compiler Architecture](Compiler-Architecture) §3.

**RFC (Request for Comments)** — The project's process for
substantial design changes (grammar, bytecode schema, semantics). See
[Contributing](Contributing) §3–5, `rfcs/`.

**Shape** (`SHAPE_TETRA`, `SHAPE_CUBE`, `SHAPE_ICOSA`, `SHAPE_SPHERE`,
`SHAPE_POLY`) — A named geometric solid built from vertices, subject to
kind-specific vertex-count constraints. See
[Language Concepts](Language-Concepts) §3.4, [Type System](Type-System) §5.

**Small-step operational semantics** — The formal notation style
(`⟨IP,S,F,Φ,t⟩ → ⟨...⟩`) used to define precise VM behavior one
instruction at a time. See [Spatial Execution Model](Spatial-Execution-Model) §4.

**Spatial Field** (`SpatialField<V>`) — The VM's sole long-lived storage
mechanism, a `HashMap<PhiPiAddress, V>`. See [Memory Model](Memory-Model) §3.

**Span** (`Span`) — A byte-range-plus-file-id source-location marker
attached to every token and AST node, used for diagnostics. See
[Parser Design](Parser-Design) §2.2,
[Abstract Spatial Syntax Tree](Abstract-Spatial-Syntax-Tree) §6.

**Structural type checking** — The current type checker's approach:
validating vertex counts and pulse-origin existence, without full
expression-level type inference. See [Type System](Type-System) §2.

## 6. Terms T–Z

**Tick** (simulation tick) — The VM's discrete time counter, currently
advanced by exactly one per dispatched instruction. See
[Spatial Execution Model](Spatial-Execution-Model) §4, §7.

**Turing-completeness** — A computational-power property currently
**unresolved** for Eye of Horus's executable core, pending control-flow
lowering. See [Type System](Type-System) §6, [FAQ](FAQ) §2.

**Type Annotation** (`TypeAnnotation`) — A parsed but not-yet-enforced
type-name annotation attached to `LET`/`FN` declarations. See
[Type System](Type-System) §2, [Abstract Spatial Syntax Tree](Abstract-Spatial-Syntax-Tree) §4.

**Unbound-name fallback** — The current (flagged-as-problematic) VM
behavior of resolving `Load`/`Store` on an unrecognized name to the origin
address rather than raising an error. See [Memory Model](Memory-Model) §5,
[FAQ](FAQ) §8.

**Vertex** (`VERTEX`) — A named point in 3-D space, the atomic unit of
spatial reference in the language. See
[Language Concepts](Language-Concepts) §3.2.

**Vertex table** — The VM's auxiliary `HashMap<String, Coord3D>` bridging
named references to spatial addresses. See
[Spatial Execution Model](Spatial-Execution-Model) §6,
[Memory Model](Memory-Model) §4.

**`Value`** — The VM's runtime value domain: `Float`, `Bool`, `Str`,
`Coord`, `Unit`. See [Spatial Execution Model](Spatial-Execution-Model) §2,
[Type System](Type-System) §3.

**Wavefront** — The expanding spherical boundary of a pulse's activation
radius at a given tick. See [Pulse Engine](Pulse-Engine) §4.

## 7. Implementation Notes

Entries in this glossary are cross-linked bidirectionally in spirit —
every concept page that introduces a term of art also appears as this
glossary's citation for that term — but this page itself is maintained by
hand rather than auto-generated. If a new term of art is introduced on any
page, adding it here in the same pull request is expected, per
[Contributing](Contributing) §6's documentation-obligations discipline.

## 8. Future Improvements

- Consider auto-generating at least the cross-link portion of this
  glossary from structured metadata (e.g., a `<!-- glossary: term -->`
  comment convention on defining pages), reducing the manual-maintenance
  burden and risk of drift as the wiki grows.
- Add a reverse index (page → terms it defines) as a complementary view,
  useful for reviewers checking whether a new page's terminology has been
  properly glossed.

---

## Footer

**Eye of Horus Wiki** · Page 20 of 20 · *Glossary*
Maintained alongside the reference implementation at
[github.com/Ciprian-LocalPulse/Eye-of-Horus](https://github.com/Ciprian-LocalPulse/Eye-of-Horus).
Licensed under Apache-2.0.

**Previous:** [← FAQ](FAQ) · **Back to:** [Home](Home)

---

*This concludes the 20-page Eye of Horus Wiki. Every page follows the
same documentation discipline: implementation status is always explicit,
every diagram corresponds to real code or is marked conceptual, and every
claim about theoretical properties is either proven, tested, or flagged as
an open question. Corrections and expansions are welcome via the process
described in [Contributing](Contributing).*
