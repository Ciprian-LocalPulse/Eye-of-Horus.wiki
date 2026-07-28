<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Language Concepts</h1>
<blockquote>
<p><strong>Navigation:</strong> <a href="https://claude.ai/chat/Home">Home</a> · <a href="https://claude.ai/chat/Getting-Started">Getting Started</a> · Language Concepts · <a href="https://claude.ai/chat/Project-Architecture">Project Architecture</a> · <a href="https://claude.ai/chat/Spatial-Execution-Model">Spatial Execution Model</a> · <a href="https://claude.ai/chat/Compiler-Architecture">Compiler Architecture</a> · <a href="https://claude.ai/chat/Parser-Design">Parser Design</a> · <a href="https://claude.ai/chat/Abstract-Spatial-Syntax-Tree">Abstract Spatial Syntax Tree</a> · <a href="https://claude.ai/chat/Intermediate-Representation">Intermediate Representation</a> · <a href="https://claude.ai/chat/Pulse-Engine">Pulse Engine</a> · <a href="https://claude.ai/chat/Memory-Model">Memory Model</a> · <a href="https://claude.ai/chat/Coordinate-System">Coordinate System</a> · <a href="https://claude.ai/chat/Type-System">Type System</a> · <a href="https://claude.ai/chat/Standard-Library">Standard Library</a> · <a href="https://claude.ai/chat/Repository-Structure">Repository Structure</a> · <a href="https://claude.ai/chat/Design-Principles">Design Principles</a> · <a href="https://claude.ai/chat/Performance">Performance</a> · <a href="https://claude.ai/chat/Contributing">Contributing</a> · <a href="https://claude.ai/chat/FAQ">FAQ</a> · <a href="https://claude.ai/chat/Glossary">Glossary</a></p>
</blockquote>
<hr>
<h2>1. Purpose of this page</h2>
<p>This page builds the conceptual vocabulary needed to read every other page
in this wiki. It introduces Eye of Horus's core abstractions — origin,
vertex, edge, shape, pulse, activation, and the spatial field — at the
level of "what is this and why does the language have it," deferring
formal definitions to the pages that specialize in each concept
(<a href="https://claude.ai/chat/Coordinate-System">Coordinate System</a>, <a href="https://claude.ai/chat/Pulse-Engine">Pulse Engine</a>,
<a href="https://claude.ai/chat/Memory-Model">Memory Model</a>, <a href="https://claude.ai/chat/Type-System">Type System</a>).</p>
<p>If <a href="https://claude.ai/chat/Getting-Started">Getting Started</a> taught you <em>how to run</em> a program,
this page teaches you <em>how to think about</em> what that program means.</p>
<h2>2. The foundational shift: memory as geometry</h2>
<p>In a conventional language, when you write:</p>
<pre><code class="language-python">x = 5
y = x + 1
</code></pre>
<p><code>x</code> is bound to a memory cell somewhere in a flat, linear address space you
don't normally think about. The <em>value</em> of <code>x</code> (5) and the <em>location</em> of
<code>x</code> (some byte offset) are conceptually unrelated — the location is an
implementation detail the language deliberately hides.</p>
<p>Eye of Horus inverts this relationship. Every value that participates in
spatial computation is associated with a literal point in three-dimensional
space, and that point is not hidden — it is the primary thing you declare:</p>
<pre><code class="language-eoh">VERTEX A 1.0, 0.0, 0.0
</code></pre>
<p>Here, <code>A</code> is not "a variable that happens to be near coordinate (1,0,0)" —
<code>A</code> <em>is</em> the point <code>(1,0,0)</code>, given a name for reference. Internally, the
value associated with <code>A</code> is stored at a lattice address deterministically
derived from that exact position (see <a href="https://claude.ai/chat/Memory-Model">Memory Model</a> and
<a href="https://claude.ai/chat/Coordinate-System">Coordinate System</a> for the precise addressing
function). This is the foundational conceptual shift the rest of the
language builds on: <strong>position is not incidental, it is the address.</strong></p>
<h2>3. The core vocabulary</h2>
<h3>3.1 Origin</h3>
<pre><code class="language-eoh">ORIGIN 0.0, 0.0, 0.0
</code></pre>
<p><code>ORIGIN</code> establishes the coordinate reference point for a module. While the
current reference implementation treats this largely as a documentation and
future-extensibility anchor (see <a href="https://claude.ai/chat/Coordinate-System">Coordinate System</a> §4
for its planned role in multi-module coordinate-frame composition), it is
idiomatic to declare it explicitly at the top of every <code>.eoh</code> file, both for
readability and to reserve the semantic space for planned features
(non-zero-origin coordinate frames, module composition) without a breaking
grammar change.</p>
<h3>3.2 Vertex</h3>
<pre><code class="language-eoh">VERTEX &lt;name&gt; &lt;x&gt;, &lt;y&gt;, &lt;z&gt;
</code></pre>
<p>A vertex is a named point in space. It is the atomic unit of spatial
reference in Eye of Horus — shapes are built from vertices, pulses
originate at vertices, and edges connect them. Every vertex name must be
declared before use; there is no implicit vertex creation.</p>
<h3>3.3 Edge</h3>
<pre><code class="language-eoh">EDGE &lt;from&gt; -&gt; &lt;to&gt;
</code></pre>
<p>An edge is a directed connection between two named vertices. In the current
reference implementation, edges are primarily <strong>structural metadata</strong> —
they inform shape composition and are available for visualization tooling —
rather than themselves triggering VM behavior. See
<a href="https://claude.ai/chat/Abstract-Spatial-Syntax-Tree">Abstract Spatial Syntax Tree</a> §4 for how
edges are represented, and <a href="https://claude.ai/chat/Pulse-Engine">Pulse Engine</a> §6 for the planned
(not yet implemented) extension where edges could constrain or guide pulse
propagation rather than only isotropic expansion.</p>
<h3>3.4 Shape</h3>
<pre><code class="language-eoh">SHAPE_TETRA &lt;name&gt; &lt;v1&gt;, &lt;v2&gt;, &lt;v3&gt;, &lt;v4&gt;
SHAPE_CUBE  &lt;name&gt; &lt;anchor&gt;, size=&lt;expr&gt;
SHAPE_ICOSA &lt;name&gt; &lt;v1&gt;, ..., &lt;v12&gt;
SHAPE_SPHERE &lt;name&gt; &lt;center&gt;, r=&lt;expr&gt;
</code></pre>
<p>A shape is a named geometric solid constructed from previously-declared
vertices (plus, for <code>CUBE</code> and <code>SPHERE</code>, a scalar parameter). Each shape
kind carries a <strong>vertex-count constraint</strong> enforced at type-check time:</p>

Shape kind | Required vertices | Additional parameter
-- | -- | --
SHAPE_TETRA | exactly 4 | —
SHAPE_ICOSA | exactly 12 | —
SHAPE_CUBE | 1 (anchor corner) | size (edge length)
SHAPE_SPHERE | 1 (center) | r (radius)
SHAPE_POLY | ≥ 3 | —


<p>This table is illustrative, not a claim of equivalence or superiority in
any direction — see <a href="https://github.com/Ciprian-LocalPulse/Eye-of-Horus/blob/main/whitepaper/eye-of-horus-whitepaper.md#2-related-work">Related Work discussion in the whitepaper</a>
for a fuller treatment of intellectual lineage.</p>
<h2>8. Best Practices</h2>
<ul>
<li><strong>Declare vertices before you need them geometrically</strong>, even though the
language does not require a particular file-level ordering beyond
"declared before referenced" — grouping related vertex declarations
together (e.g. all four corners of a shape) improves readability far more
than the compiler requires.</li>
<li><strong>Name vertices semantically</strong>, not <code>V1</code>, <code>V2</code>, <code>V3</code> — a name like
<code>PIVOT</code> or <code>LIGHT_SOURCE</code> communicates the vertex's <em>role</em> in your
program's geometry, which matters more in this language than in most,
since position and meaning are so tightly coupled.</li>
<li><strong>Reason about pulse velocity in the same units as your coordinates.</strong>
Since <code>radius(t) = elapsed_ticks × velocity</code>, an easy way to build
intuition is to pick simple round-number velocities (<code>1.0</code>) while
learning, then experiment with named constants like <code>φ ≈ 1.618</code> once the
timing model is familiar.</li>
<li><strong>Treat <code>EDGE</code> declarations as documentation of intent</strong> until the
planned edge-guided-propagation feature (<a href="https://claude.ai/chat/Pulse-Engine">Pulse Engine</a> §6)
lands — don't assume they currently affect activation timing.</li>
</ul>
<h2>9. Implementation Notes</h2>
<ul>
<li>All six core declaration forms (<code>ORIGIN</code>, <code>VERTEX</code>, <code>EDGE</code>, <code>SHAPE_*</code>,
<code>PULSE_HIGGS</code>, plus <code>LET</code>/<code>FN</code>/<code>IMPORT</code> for the computational subset) are
parsed by dedicated methods in <code>eoh-parser</code>'s <code>Parser</code> struct — see
<a href="https://claude.ai/chat/Parser-Design">Parser Design</a> §4 for the method-to-grammar-rule mapping.</li>
<li>The AST node types for each concept in this page live in
<code>eoh-ast::{OriginDecl, VertexDecl, EdgeDecl, ShapeDecl, PulseDecl}</code> — see
<a href="https://claude.ai/chat/Abstract-Spatial-Syntax-Tree">Abstract Spatial Syntax Tree</a> for the full
type definitions.</li>
<li>Vertex-count validation (§3.4) is implemented as
<code>Shape::validate_vertex_count</code> in <code>eoh-core::primitives</code>, and is unit
tested directly (<code>tetrahedron_vertex_count_validated</code> in that module).</li>
</ul>
<h2>10. Future Improvements</h2>
<ul>
<li>A <code>SHAPE_POLY</code> extension with planarity and convexity validation, beyond
the current "at least 3 vertices" check, is planned — see
<a href="https://claude.ai/chat/Type-System">Type System</a> §7.</li>
<li>Multi-module <code>ORIGIN</code> composition (allowing a module to declare its
coordinate frame relative to an imported module's origin) is a design
space explored conceptually in <a href="https://claude.ai/chat/Coordinate-System">Coordinate System</a> §4
but not yet specified as an RFC.</li>
<li>Edge-guided (non-isotropic) pulse propagation, where a pulse could be
constrained to travel along declared edges rather than expand freely
through space, is noted as an open research direction in
<a href="https://claude.ai/chat/Pulse-Engine">Pulse Engine</a> §6.</li>
</ul>
<hr>
<h2>Footer</h2>
<p><strong>Eye of Horus Wiki</strong> · Page 3 of 20 · <em>Language Concepts</em>
Maintained alongside the reference implementation at
<a href="https://github.com/Ciprian-LocalPulse/Eye-of-Horus">github.com/Ciprian-LocalPulse/Eye-of-Horus</a>.
Licensed under Apache-2.0.</p>
<p><strong>Previous:</strong> <a href="https://claude.ai/chat/Getting-Started">← Getting Started</a> · <strong>Next:</strong> <a href="https://claude.ai/chat/Project-Architecture">Project Architecture →</a></p></body></html><!--EndFragment-->
</body>
</html># Language Concepts

> **Navigation:** [[Home](https://claude.ai/chat/Home)](Home) · [[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started) · Language Concepts · [[Project Architecture](https://claude.ai/chat/Project-Architecture)](Project-Architecture) · [[Spatial Execution Model](https://claude.ai/chat/Spatial-Execution-Model)](Spatial-Execution-Model) · [[Compiler Architecture](https://claude.ai/chat/Compiler-Architecture)](Compiler-Architecture) · [[Parser Design](https://claude.ai/chat/Parser-Design)](Parser-Design) · [[Abstract Spatial Syntax Tree](https://claude.ai/chat/Abstract-Spatial-Syntax-Tree)](Abstract-Spatial-Syntax-Tree) · [[Intermediate Representation](https://claude.ai/chat/Intermediate-Representation)](Intermediate-Representation) · [[Pulse Engine](https://claude.ai/chat/Pulse-Engine)](Pulse-Engine) · [[Memory Model](https://claude.ai/chat/Memory-Model)](Memory-Model) · [[Coordinate System](https://claude.ai/chat/Coordinate-System)](Coordinate-System) · [[Type System](https://claude.ai/chat/Type-System)](Type-System) · [[Standard Library](https://claude.ai/chat/Standard-Library)](Standard-Library) · [[Repository Structure](https://claude.ai/chat/Repository-Structure)](Repository-Structure) · [[Design Principles](https://claude.ai/chat/Design-Principles)](Design-Principles) · [[Performance](https://claude.ai/chat/Performance)](Performance) · [[Contributing](https://claude.ai/chat/Contributing)](Contributing) · [[FAQ](https://claude.ai/chat/FAQ)](FAQ) · [[Glossary](https://claude.ai/chat/Glossary)](Glossary)

---

## 1. Purpose of this page

This page builds the conceptual vocabulary needed to read every other page
in this wiki. It introduces Eye of Horus's core abstractions — origin,
vertex, edge, shape, pulse, activation, and the spatial field — at the
level of "what is this and why does the language have it," deferring
formal definitions to the pages that specialize in each concept
([[Coordinate System](https://claude.ai/chat/Coordinate-System)](Coordinate-System), [[Pulse Engine](https://claude.ai/chat/Pulse-Engine)](Pulse-Engine),
[[Memory Model](https://claude.ai/chat/Memory-Model)](Memory-Model), [[Type System](https://claude.ai/chat/Type-System)](Type-System)).

If [[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started) taught you *how to run* a program,
this page teaches you *how to think about* what that program means.

## 2. The foundational shift: memory as geometry

In a conventional language, when you write:

```python
x = 5
y = x + 1
```

`x` is bound to a memory cell somewhere in a flat, linear address space you
don't normally think about. The *value* of `x` (5) and the *location* of
`x` (some byte offset) are conceptually unrelated — the location is an
implementation detail the language deliberately hides.

Eye of Horus inverts this relationship. Every value that participates in
spatial computation is associated with a literal point in three-dimensional
space, and that point is not hidden — it is the primary thing you declare:

```eoh
VERTEX A 1.0, 0.0, 0.0
```

Here, `A` is not "a variable that happens to be near coordinate (1,0,0)" —
`A` *is* the point `(1,0,0)`, given a name for reference. Internally, the
value associated with `A` is stored at a lattice address deterministically
derived from that exact position (see [[Memory Model](https://claude.ai/chat/Memory-Model)](Memory-Model) and
[[Coordinate System](https://claude.ai/chat/Coordinate-System)](Coordinate-System) for the precise addressing
function). This is the foundational conceptual shift the rest of the
language builds on: **position is not incidental, it is the address.**

## 3. The core vocabulary

### 3.1 Origin

```eoh
ORIGIN 0.0, 0.0, 0.0
```

`ORIGIN` establishes the coordinate reference point for a module. While the
current reference implementation treats this largely as a documentation and
future-extensibility anchor (see [[Coordinate System](https://claude.ai/chat/Coordinate-System)](Coordinate-System) §4
for its planned role in multi-module coordinate-frame composition), it is
idiomatic to declare it explicitly at the top of every `.eoh` file, both for
readability and to reserve the semantic space for planned features
(non-zero-origin coordinate frames, module composition) without a breaking
grammar change.

### 3.2 Vertex

```eoh
VERTEX <name> <x>, <y>, <z>
```

A vertex is a named point in space. It is the atomic unit of spatial
reference in Eye of Horus — shapes are built from vertices, pulses
originate at vertices, and edges connect them. Every vertex name must be
declared before use; there is no implicit vertex creation.

### 3.3 Edge

```eoh
EDGE <from> -> <to>
```

An edge is a directed connection between two named vertices. In the current
reference implementation, edges are primarily **structural metadata** —
they inform shape composition and are available for visualization tooling —
rather than themselves triggering VM behavior. See
[[Abstract Spatial Syntax Tree](https://claude.ai/chat/Abstract-Spatial-Syntax-Tree)](Abstract-Spatial-Syntax-Tree) §4 for how
edges are represented, and [[Pulse Engine](https://claude.ai/chat/Pulse-Engine)](Pulse-Engine) §6 for the planned
(not yet implemented) extension where edges could constrain or guide pulse
propagation rather than only isotropic expansion.

### 3.4 Shape

```eoh
SHAPE_TETRA <name> <v1>, <v2>, <v3>, <v4>
SHAPE_CUBE  <name> <anchor>, size=<expr>
SHAPE_ICOSA <name> <v1>, ..., <v12>
SHAPE_SPHERE <name> <center>, r=<expr>
```

A shape is a named geometric solid constructed from previously-declared
vertices (plus, for `CUBE` and `SPHERE`, a scalar parameter). Each shape
kind carries a **vertex-count constraint** enforced at type-check time:

| Shape kind | Required vertices | Additional parameter |
|---|---|---|
| `SHAPE_TETRA` | exactly 4 | — |
| `SHAPE_ICOSA` | exactly 12 | — |
| `SHAPE_CUBE` | 1 (anchor corner) | `size` (edge length) |
| `SHAPE_SPHERE` | 1 (center) | `r` (radius) |
| `SHAPE_POLY` | ≥ 3 | — |

Violating a vertex-count constraint is a compile-time geometry error, not a
runtime failure — see [[Type System](https://claude.ai/chat/Type-System)](Type-System) §3 for the full validation
rules and [[Compiler Architecture](https://claude.ai/chat/Compiler-Architecture)](Compiler-Architecture) §4 for where this
check runs in the pipeline.

### 3.5 Pulse

```eoh
PULSE_HIGGS <origin>, v=<velocity>
```

A pulse is the language's execution trigger: an expanding spherical
wavefront, originating at a named vertex, propagating at a configurable
velocity (spatial units per simulation tick). This is the concept that most
sharply distinguishes Eye of Horus from conventional languages, and it has
its own dedicated page — [[Pulse Engine](https://claude.ai/chat/Pulse-Engine)](Pulse-Engine) — covering the full
formal model, the monotonicity property, and worked timing examples.

### 3.6 Activation

A point (and, by extension, any shape whose vertices include that point) is
**activated** at simulation tick `t` if some live pulse's wavefront has
reached it by that tick — formally, if the Euclidean distance from the
pulse's origin to the point is at most the wavefront's radius at `t`. See
[[Spatial Execution Model](https://claude.ai/chat/Spatial-Execution-Model)](Spatial-Execution-Model) §3 for the formal
definition and its proven monotonicity property.

### 3.7 The spatial field

Underlying all of the above is the **spatial field**: the VM's sole storage
mechanism, mapping quantized spatial addresses to values. There is no
separate "heap" and "stack" in the conventional sense — see
[[Memory Model](https://claude.ai/chat/Memory-Model)](Memory-Model) for the complete treatment.

## 4. A conceptual map of how these fit together

```mermaid
graph TD
    O["ORIGIN\n(coordinate reference)"] -.anchors.-> V

    V["VERTEX\n(named point)"] -->|"composed into"| S["SHAPE_*\n(geometric solid)"]
    V -->|"connected by"| E["EDGE\n(directed metadata link)"]
    V -->|"is the source of"| P["PULSE_HIGGS\n(expanding wavefront)"]

    P -->|"propagates outward, reaches"| V2["other VERTEX instances"]
    V2 -->|"once reached, is"| A["Activated"]
    A -->|"eligible for"| X["VM dispatch / evaluation"]

    V -->|"stored via"| F["Spatial Field\n(phi-pi addressed store)"]

    style O fill:#0f3460,stroke:#e94560,color:#fff
    style P fill:#e94560,stroke:#fff,color:#fff
    style A fill:#16213e,stroke:#0f3460,color:#fff
```

ASCII equivalent for plain-text contexts:

```text
   ORIGIN
     |
     v  (anchors)
  VERTEX --------> SHAPE (composed from vertices)
     |  \
     |   \--------> EDGE (directed metadata)
     |
     v  (source of)
  PULSE_HIGGS
     |
     v  (propagates, reaches other vertices)
  ACTIVATION  ---->  eligible for VM dispatch
```

## 5. Worked example, concept by concept

Consider this program, annotated line by line with the concept it invokes:

```eoh
ORIGIN 0.0, 0.0, 0.0              // §3.1 — coordinate reference

VERTEX A 1.0, 1.0, 1.0            // §3.2 — a named point
VERTEX B 1.0, -1.0, -1.0          // §3.2
VERTEX C -1.0, 1.0, -1.0          // §3.2
VERTEX D -1.0, -1.0, 1.0          // §3.2

EDGE A -> B                       // §3.3 — structural metadata
EDGE A -> C
EDGE A -> D

SHAPE_TETRA T1 A, B, C, D         // §3.4 — vertex-count-constrained solid

PULSE_HIGGS A, v=1.618            // §3.5 — activation trigger
```

Under the pulse-activation semantics ([[Spatial Execution Model](https://claude.ai/chat/Spatial-Execution-Model)](Spatial-Execution-Model)),
this program declares a tetrahedron and emits a pulse from one of its
vertices. As simulation ticks advance, the pulse's wavefront radius grows;
once it exceeds the distance from `A` to `B`, `C`, and `D` respectively,
each becomes activated in turn — `B`, `C`, and `D` are equidistant from `A`
in this particular tetrahedron (each at distance `2√2`), so in this
specific example they activate simultaneously.

## 6. What Eye of Horus is *not* (common misconceptions)

It is worth being explicit about several things newcomers sometimes assume
incorrectly:

- **It is not a 3-D graphics or game-engine DSL.** There is no rendering
  pipeline, no camera, no frame loop. The "3-D" in Eye of Horus refers to
  the *addressing and execution model*, not to a visual output — though
  visualization tooling for pulse propagation is a planned feature (see
  [[Vision](https://github.com/Ciprian-LocalPulse/Eye-of-Horus/blob/main/VISION.md)](https://github.com/Ciprian-LocalPulse/Eye-of-Horus/blob/main/VISION.md)).
- **It is not a physics simulation engine.** "Higgs pulse" is a metaphor
  borrowed from particle physics for "a field that triggers other things on
  contact." Eye of Horus makes no claim of modeling real particle physics —
  see [[Pulse Engine](https://claude.ai/chat/Pulse-Engine)](Pulse-Engine) §1 for the explicit non-claim.
- **The phi-pi addressing scheme is not cryptographic.** It is a public,
  deterministic quantization function used purely to organize VM storage.
  See [[Memory Model](https://claude.ai/chat/Memory-Model)](Memory-Model) §5 and [[Coordinate System](https://claude.ai/chat/Coordinate-System)](Coordinate-System) §3
  for the explicit security non-claims.
- **It is not (yet) proven Turing-complete.** Control flow (`IF`, `LOOP`)
  parses today but is not wired into VM dispatch. See
  [[Type System](https://claude.ai/chat/Type-System)](Type-System) §6 and [[FAQ](https://claude.ai/chat/FAQ)](FAQ) for the current, honest
  status of this open question.

## 7. Comparison with conventional and adjacent models

| Property | Conventional (von Neumann) languages | Cellular automata | Eye of Horus |
|---|---|---|---|
| Memory addressing | Flat, linear | Grid cell index | Continuous 3-D coordinate, quantized via phi-pi lattice |
| Execution driver | Program counter, sequential | Global synchronous update rule | Propagating pulse wavefront (asynchronous by distance) |
| Locality | Not inherent to the model | Inherent (neighborhood rules) | Inherent (distance-based activation) |
| Determinism | Deterministic (absent concurrency) | Deterministic | Deterministic (see [[Spatial Execution Model](https://claude.ai/chat/Spatial-Execution-Model)](Spatial-Execution-Model) §5 for known rough edges) |
| Maturity | Decades of tooling, hardware co-design | Decades of theoretical study | Pre-alpha research implementation |

This table is illustrative, not a claim of equivalence or superiority in
any direction — see [[Related Work discussion in the whitepaper](https://github.com/Ciprian-LocalPulse/Eye-of-Horus/blob/main/whitepaper/eye-of-horus-whitepaper.md#2-related-work)](https://github.com/Ciprian-LocalPulse/Eye-of-Horus/blob/main/whitepaper/eye-of-horus-whitepaper.md#2-related-work)
for a fuller treatment of intellectual lineage.

## 8. Best Practices

- **Declare vertices before you need them geometrically**, even though the
  language does not require a particular file-level ordering beyond
  "declared before referenced" — grouping related vertex declarations
  together (e.g. all four corners of a shape) improves readability far more
  than the compiler requires.
- **Name vertices semantically**, not `V1`, `V2`, `V3` — a name like
  `PIVOT` or `LIGHT_SOURCE` communicates the vertex's *role* in your
  program's geometry, which matters more in this language than in most,
  since position and meaning are so tightly coupled.
- **Reason about pulse velocity in the same units as your coordinates.**
  Since `radius(t) = elapsed_ticks × velocity`, an easy way to build
  intuition is to pick simple round-number velocities (`1.0`) while
  learning, then experiment with named constants like `φ ≈ 1.618` once the
  timing model is familiar.
- **Treat `EDGE` declarations as documentation of intent** until the
  planned edge-guided-propagation feature ([[Pulse Engine](https://claude.ai/chat/Pulse-Engine)](Pulse-Engine) §6)
  lands — don't assume they currently affect activation timing.

## 9. Implementation Notes

- All six core declaration forms (`ORIGIN`, `VERTEX`, `EDGE`, `SHAPE_*`,
  `PULSE_HIGGS`, plus `LET`/`FN`/`IMPORT` for the computational subset) are
  parsed by dedicated methods in `eoh-parser`'s `Parser` struct — see
  [[Parser Design](https://claude.ai/chat/Parser-Design)](Parser-Design) §4 for the method-to-grammar-rule mapping.
- The AST node types for each concept in this page live in
  `eoh-ast::{OriginDecl, VertexDecl, EdgeDecl, ShapeDecl, PulseDecl}` — see
  [[Abstract Spatial Syntax Tree](https://claude.ai/chat/Abstract-Spatial-Syntax-Tree)](Abstract-Spatial-Syntax-Tree) for the full
  type definitions.
- Vertex-count validation (§3.4) is implemented as
  `Shape::validate_vertex_count` in `eoh-core::primitives`, and is unit
  tested directly (`tetrahedron_vertex_count_validated` in that module).

## 10. Future Improvements

- A `SHAPE_POLY` extension with planarity and convexity validation, beyond
  the current "at least 3 vertices" check, is planned — see
  [[Type System](https://claude.ai/chat/Type-System)](Type-System) §7.
- Multi-module `ORIGIN` composition (allowing a module to declare its
  coordinate frame relative to an imported module's origin) is a design
  space explored conceptually in [[Coordinate System](https://claude.ai/chat/Coordinate-System)](Coordinate-System) §4
  but not yet specified as an RFC.
- Edge-guided (non-isotropic) pulse propagation, where a pulse could be
  constrained to travel along declared edges rather than expand freely
  through space, is noted as an open research direction in
  [[Pulse Engine](https://claude.ai/chat/Pulse-Engine)](Pulse-Engine) §6.

---

## Footer

**Eye of Horus Wiki** · Page 3 of 20 · *Language Concepts*
Maintained alongside the reference implementation at
[[github.com/Ciprian-LocalPulse/Eye-of-Horus](https://github.com/Ciprian-LocalPulse/Eye-of-Horus)](https://github.com/Ciprian-LocalPulse/Eye-of-Horus).
Licensed under Apache-2.0.

**Previous:** [[← Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started) · **Next:** [[Project Architecture →](https://claude.ai/chat/Project-Architecture)](Project-Architecture)