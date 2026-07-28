# Memory Model



## 1. Purpose of this page, and an explicit non-claim

This page documents how Eye of Horus stores program state — the
**spatial field** — and the addressing scheme underneath it. As with
[Pulse Engine](Pulse-Engine) §1, this page opens with a clarification the
project considers important enough to state directly:

> **The phi-pi addressing scheme has no cryptographic or security
> properties whatsoever.** It is a public, deterministic quantization
> function — mathematically no different in kind from choosing a hash
> function for a `HashMap` — used purely to organize the virtual machine's
> storage layout. It provides no confidentiality, no collision resistance
> suitable for any security purpose, and no relationship to established
> cryptographic primitives. See [Coordinate System](Coordinate-System) §3
> for the full non-claims statement and §5 of this page for why this
> matters practically.

## 2. Why there is no separate heap and stack

Conventional languages distinguish a **stack** (fast, LIFO-ordered,
holding function-local data with statically-known lifetimes) from a
**heap** (slower, arbitrarily-ordered, holding data with dynamic
lifetimes). Eye of Horus's reference VM has no such distinction for
program state: there is exactly one long-lived storage mechanism, the
**spatial field**, plus a short-lived **operand stack** used only for
evaluating expressions mid-instruction (not for storing named bindings).

```mermaid
graph TD
    subgraph "Conventional language memory model"
        CS["Call stack\n(function frames,\nlocal variables)"]
        CH["Heap\n(dynamically allocated\nobjects)"]
    end

    subgraph "Eye of Horus memory model"
        OS["Operand stack\n(transient expression\nevaluation only)"]
        SF["Spatial field\n(ALL named bindings,\naddressed by position)"]
    end

    style SF fill:#533483,stroke:#fff,color:#fff
```

Every `LET` binding, every vertex's associated value, and every value a
`FN` body computes and stores is written to the spatial field, addressed by
the phi-pi lattice cell corresponding to some spatial position — never to
an anonymous stack slot or heap allocation in the conventional sense. This
is the direct, load-bearing consequence of the "space is memory" principle
introduced in [Language Concepts](Language-Concepts) §2.

## 3. The `SpatialField<V>` data structure

```rust
pub struct SpatialField<V> {
    cells: HashMap<PhiPiAddress, V>,
}

impl<V: Clone> SpatialField<V> {
    pub fn write(&mut self, addr: PhiPiAddress, value: V);
    pub fn read(&self, addr: &PhiPiAddress) -> Option<&V>;
    pub fn consume(&mut self, addr: &PhiPiAddress) -> Option<V>;
    pub fn occupied(&self) -> usize;
    pub fn iter(&self) -> impl Iterator<Item = (&PhiPiAddress, &V)>;
}
```

Structurally, `SpatialField<V>` is a thin, generic wrapper around
`HashMap<PhiPiAddress, V>` — there is no custom hashing, probing, or cache
optimization beyond what Rust's standard `HashMap` provides by default.
This is a deliberate "simplest thing that could possibly work" choice for
the current pre-alpha stage: any locality benefit the phi-pi addressing
scheme's mathematical structure might offer (see
[Coordinate System](Coordinate-System) §5) is not currently exploited by a
specialized data structure — it is, as of this writing, an **unverified
hypothesis**, not an implemented optimization. See §7 for the honest
status of this open question.

## 4. How names become addresses

Eye of Horus's `Load`/`Store`/`DeclareVertex` bytecode instructions
(see [Intermediate Representation](Intermediate-Representation) §3) refer
to values *by name* (a `String`, e.g. `"A"` or `"scale"`), while the
spatial field is addressed *by quantized position*
(`PhiPiAddress`). The bridge between these two is the VM's auxiliary
**vertex table**, `HashMap<String, Coord3D>`:

```mermaid
sequenceDiagram
    participant Instr as Store("scale")
    participant VT as Vertex Table
    participant Addr as α (phi-pi function)
    participant SF as Spatial Field

    Instr->>VT: lookup "scale" -> Coord3D (or ORIGIN if unbound)
    VT-->>Instr: coordinate c
    Instr->>Addr: α(c)
    Addr-->>Instr: PhiPiAddress
    Instr->>SF: write(address, value)
```

This two-step resolution (name → coordinate → address) is why every
`LET`-bound value is, underneath the language's surface syntax, still
fundamentally addressed spatially — even a value with no obvious
"geometric" meaning (like a scalar `scale` factor) is stored at *some*
lattice cell, determined by whatever coordinate its binding resolves to.

## 5. The unbound-name fallback, and why it matters

**Current behavior:** if `Load`/`Store` is executed for a name not present
in the vertex table, the VM resolves its address as `α(Coord::ORIGIN)`
rather than raising an error.

**Why this is flagged prominently:** this means a `LET` binding whose name
was never associated with an explicit vertex — which, in the current
grammar, is *every* `LET` binding, since `LET` does not itself declare a
position — silently defaults to sharing the origin's storage cell with
every other unbound name. In practice, this means multiple `LET` bindings
in the same program can currently **alias each other's storage** at the
origin address, silently overwriting one another, unless each binding
happens to be associated with a distinct vertex through some other
mechanism.

This is documented as a **known semantic gap**, not a subtle feature — see
[Spatial Execution Model](Spatial-Execution-Model) §7 for the same issue
discussed at the operational-semantics level, and the project roadmap's
Phase 1 item "strict unbound-name faulting" for the planned fix (raising
`EohError::Runtime` for unbound names rather than silently defaulting).
Any program relying on multiple simultaneous `LET` bindings today should
be aware of this aliasing risk until that fix lands.

## 6. Field cell lifecycle

```mermaid
stateDiagram-v2
    [*] --> Unwritten
    Unwritten --> Occupied: write(addr, value)
    Occupied --> Occupied: write(addr, new_value)\n(overwrite)
    Occupied --> Unwritten: consume(addr)\n(removes and returns)
    Occupied --> [*]: field dropped\n(end of VM run)
```

`read()` on an unwritten cell returns `None`, which the VM's `Load`
instruction interprets as `Value::Unit` (see
[Spatial Execution Model](Spatial-Execution-Model) §4's `Load` rule) —
there is no distinction in the current model between "this address was
never written" and "this address was written with an explicit unit/void
value." This is a minor imprecision inherited from using `Option::None`
for both cases, noted here for completeness rather than as an urgent
concern.

## 7. The locality hypothesis: honestly unverified

The phi-pi addressing function (fully specified in
[Coordinate System](Coordinate-System) §2) uses the golden ratio φ as part
of its quantization constant, motivated in part by φ's well-studied
equidistribution properties in one-dimensional quasi-periodic sequences
(its continued-fraction expansion `[1;1,1,1,...]` makes it the "most
irrational" number in a precise sense relevant to those properties).

**The open question:** does this equidistribution property translate into
any measurable benefit — cache locality, reduced hash collision clustering,
or anything else — for `SpatialField<V>`'s actual storage and lookup
performance, on realistic Eye of Horus programs? **As of this writing, this
has not been benchmarked.** The choice of φ/π as the quantization constant
is currently justified by mathematical elegance and thematic consistency
with the project's broader golden-ratio motifs (see
[RFC 0001](https://github.com/Ciprian-LocalPulse/Eye-of-Horus/blob/main/rfcs/0001-phi-pi-addressing.md)),
not by a proven or even measured performance advantage. See
[Performance](Performance) §6 for the benchmark this claim awaits, and
[FAQ](FAQ) for how this question is answered when asked directly.

## 8. Best Practices

- **Do not assume `LET` bindings are isolated from each other** until
  §5's unbound-name fallback issue is resolved — if you need genuinely
  independent storage for multiple values in the current implementation,
  associate each with a distinct, explicitly declared vertex.
- **Treat `PhiPiAddress` equality, not `Coord3D` equality, as the
  relevant notion of "same storage location."** Two coordinates that are
  close but not identical may quantize to the same address (by design —
  see [Coordinate System](Coordinate-System) §4) or to different adjacent
  addresses, depending on which side of a lattice-cell boundary they fall.
- **Do not rely on any assumed locality benefit from the phi-pi scheme**
  in performance-sensitive code until §7's benchmark exists — write code
  that would be correct and reasonably efficient under a naive
  addressing scheme too.

## 9. Implementation Notes

- `SpatialField<V>` requires `V: Clone` on its impl block, even though
  most of its methods do not use cloning directly — this is a
  forward-looking bound anticipated for planned copy-on-snapshot debugging
  tooling (allowing a field's state to be captured mid-execution without
  moving it), not currently exercised by any implemented feature.
- The VM's vertex table and spatial field are two separate `HashMap`
  instances rather than a single combined structure — this separation
  exists because the vertex table's key type (`String`, a name) and the
  spatial field's key type (`PhiPiAddress`, a quantized position) serve
  genuinely different lookup purposes, and combining them would obscure
  the name-to-address resolution step described in §4.

## 10. Future Improvements

- Implement strict unbound-name faulting (§5), replacing the current
  origin-fallback default — tracked as Roadmap Phase 1, pending an RFC on
  the precise error-reporting semantics desired.
- Conduct the locality benchmark described in §7, comparing
  `SpatialField<V>`'s phi-pi-addressed `HashMap` against a naive
  coordinate-tuple-keyed baseline on representative program workloads —
  see [Performance](Performance) §6.
- Consider a specialized spatial-indexing backend (e.g., an octree or
  k-d tree) as an alternative `SpatialField` implementation if the
  benchmark in §7 demonstrates a need — explicitly deferred until such
  evidence exists, per [Design Principles](Design-Principles) §4's stance
  against premature optimization.

---

## Footer

**Eye of Horus Wiki** · Page 11 of 20 · *Memory Model*
Maintained alongside the reference implementation at
[github.com/Ciprian-LocalPulse/Eye-of-Horus](https://github.com/Ciprian-LocalPulse/Eye-of-Horus).
Licensed under Apache-2.0.

**Previous:** [← Pulse Engine](Pulse-Engine) · **Next:** [Coordinate System →](Coordinate-System)
