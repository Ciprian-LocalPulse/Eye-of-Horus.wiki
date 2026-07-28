# Coordinate System


## 1. Purpose of this page

This page is the authoritative reference for `Coord3D`, the phi-pi
addressing function `α`, and the `PhiPiAddress` lattice type — the
mathematical foundation underneath [Memory Model](Memory-Model)'s storage
scheme. Where that page explains *how the spatial field uses* addresses,
this page explains *what an address is* and the precise mathematics of how
one is computed from a coordinate.

## 2. `Coord3D`: validated continuous coordinates

```rust
pub struct Coord3D { pub x: f64, pub y: f64, pub z: f64 }

impl Coord3D {
    pub fn new(x: f64, y: f64, z: f64) -> EohResult<Self> {
        // rejects NaN, infinite, or |component| > MAX_COORD
    }
}
```

`Coord3D` is never constructed except through `Coord3D::new`, which
validates every component against two rules:

| Rule | Rejected values | Rationale |
|---|---|---|
| Finiteness | `NaN`, `+Inf`, `-Inf` | A non-finite coordinate cannot be meaningfully quantized or measured against — every downstream geometric operation (distance, midpoint, addressing) assumes finiteness |
| Magnitude bound | `\|component\| > MAX_COORD` (1,000,000.0) | Guards against unbounded coordinate values that could cause numeric instability or unreasonable memory/address-space usage in pathological programs |

This is a "parse, don't validate" discipline: because `Coord3D`'s fields
are only ever set via the validating constructor (there is no `pub`
struct-literal construction path exposed outside the crate in idiomatic
use), an invalid `Coord3D` is **unrepresentable** anywhere downstream of
construction — the type system itself, combined with constructor
discipline, rules out an entire class of runtime bugs (NaN propagation
through geometric calculations) that a validate-after-construction
approach would only catch reactively.

## 3. Explicit non-claims about the phi-pi model

Repeated here, in the specific technical form this page's audience needs,
from the summary given in [Memory Model](Memory-Model) §1:

- **No confidentiality.** Given the formula in §4 below (which is fully
  public, printed in this wiki and in the source code), any observer can
  compute the address for any coordinate, or enumerate coordinates mapping
  to a given address, trivially.
- **No collision resistance suitable for security purposes.** Collisions
  (multiple coordinates mapping to the same address) are not just possible
  but *intentional and frequent by design* — that is the entire point of
  quantization (§5). A security-relevant hash function needs the opposite
  property.
- **No relationship to established cryptographic primitives.** The
  function does not derive from, resemble, or provide guarantees
  comparable to any hash function used in cryptographic contexts (e.g.
  SHA-family, BLAKE-family). It is a spatial quantization function, full
  stop — comparable in kind to the bucketing function of a spatial hash
  grid in a physics engine or the cell-indexing scheme of a
  computer-graphics acceleration structure.

## 4. The addressing function, precisely

```
q = φ / π  ≈ 0.515036...

α(x, y, z) = ( round(x / q), round(y / q), round(z / q) )
```

where `φ = (1+√5)/2 ≈ 1.618033988749895` (the golden ratio) and
`π ≈ 3.14159265358979` (the usual circle constant), both to full `f64`
precision as defined in `eoh_core::constants`.

```rust
pub struct PhiPiAddress { pub ix: i64, pub iy: i64, pub iz: i64 }

impl PhiPiAddress {
    pub fn from_coord(c: &Coord3D) -> Self { /* implements α above */ }
    pub fn to_coord(&self) -> Coord3D { /* recovers lattice-cell center */ }
}
```

`PhiPiAddress` stores three `i64` lattice indices — an exact integer
representation, chosen specifically so that address equality is exact
integer comparison (`derive(PartialEq, Eq, Hash)`), avoiding the
floating-point-equality pitfalls that would arise from using `Coord3D`
itself as a hash-map key (see [Memory Model](Memory-Model) §3 for how this
is used).

## 5. Quantization is lossy, by design

```mermaid
graph LR
    subgraph "Continuous space"
        C1["(1.02, 0.0, 0.0)"]
        C2["(1.10, 0.0, 0.0)"]
        C3["(1.55, 0.0, 0.0)"]
    end
    subgraph "Lattice (quantum q ≈ 0.515)"
        A1["address (2,0,0)"]
        A2["address (3,0,0)"]
    end
    C1 --> A1
    C2 --> A1
    C3 --> A2
```

Because `α` rounds to the nearest multiple of `q`, multiple distinct
coordinates map to the same address whenever they fall within the same
lattice cell (a cube of side `q` centered on the lattice point, to a first
approximation — strictly, `round()` per-axis produces an axis-aligned cube
region, not a rounded/spherical one). This is **intentional**: it is what
makes the spatial field usable as a finite-cardinality storage key space
at all, given that `ℝ³` itself is uncountable. Two nearby vertices
sharing a field cell is a feature (spatial proximity implying storage
proximity) precisely as often as it is a footgun (unexpected aliasing
between vertices the programmer intended to keep distinct) — see
[Memory Model](Memory-Model) §5 for a concrete case where this lossiness
interacts badly with the current unbound-name fallback behavior.

### 5.1 Round-trip bound

`PhiPiAddress::to_coord()` recovers the **lattice cell's center**, not the
original coordinate. The maximum possible displacement between an original
coordinate and its address's recovered center is half the lattice cell's
space diagonal:

```
max round-trip error = (q · √3) / 2 ≈ 0.446
```

This bound is directly exercised by the unit test
`phi_pi_roundtrip_within_one_quantum` in `eoh-core::coordinates`, which
asserts the round-trip distance stays below `q` (a looser, easily-verified
bound implying the tighter one above).

## 6. Why φ/π specifically — and what remains unproven

As detailed in [RFC 0001](https://github.com/Ciprian-LocalPulse/Eye-of-Horus/blob/main/rfcs/0001-phi-pi-addressing.md),
the choice of `q = φ/π` rather than, say, `q = 0.5` or `q = 1.0`, rests on
two stated rationales:

1. **Thematic consistency** with the project's broader golden-ratio motifs
   (e.g. `eoh_stdlib::math::fibonacci_sphere`, `golden_angle` — see
   [Standard Library](Standard-Library) §4).
2. **A speculative locality hypothesis**: φ's continued-fraction expansion
   `[1;1,1,1,...]` gives it well-studied equidistribution properties in
   *one-dimensional* quasi-periodic sequences (e.g. the Fibonacci word,
   the three-distance theorem for irrational rotations). Whether this
   translates into any measurable three-dimensional storage-locality
   benefit for `SpatialField<V>` is **explicitly unverified** — see
   [Memory Model](Memory-Model) §7 and [Performance](Performance) §6 for
   the benchmark this hypothesis awaits.

No claim stronger than "mathematically elegant and thematically motivated,
with an unverified but plausible locality hypothesis" should be attributed
to this design choice.

## 7. Coordinate operations

| Operation | Signature | Notes |
|---|---|---|
| `distance` | `Coord3D::distance(&self, other: &Coord3D) -> f64` | Standard Euclidean distance; used directly by the pulse activation predicate ([Pulse Engine](Pulse-Engine) §3) |
| `midpoint` | `Coord3D::midpoint(&self, other: &Coord3D) -> Coord3D` | Arithmetic mean of two coordinates |
| `ORIGIN` | `Coord3D::ORIGIN: Coord3D` (associated constant) | The point `(0,0,0)`; used as the unbound-name fallback (see [Memory Model](Memory-Model) §5) |

`Coord3D` also derives `Hash` via a manual implementation wrapping each
component in `ordered_float::OrderedFloat` — necessary because `f64` does
not implement `Hash`/`Eq` directly (due to `NaN`'s non-reflexive equality),
and `Coord3D::new`'s validation already rules out `NaN` by construction,
making the `OrderedFloat` wrapping safe and total in practice.

## 8. Best Practices

- **Never construct `Coord3D` via a struct literal in new code** — always
  go through `Coord3D::new` and propagate its `EohResult`, even in test
  code, to keep the "parse, don't validate" invariant from §2 intact
  throughout the codebase.
- **Reason about address collisions explicitly when writing tests that
  involve multiple nearby vertices** — if two vertices' positions round to
  the same `PhiPiAddress`, they will share a spatial-field cell (§5),
  which may or may not be the test's intent.
- **Do not use `PhiPiAddress::to_coord()` expecting to recover an original
  input coordinate exactly** — it recovers the lattice-cell center, per
  §5.1's round-trip bound, not the original point.

## 9. Implementation Notes

- `MAX_COORD` (1,000,000.0) is defined in `eoh_core::constants` and
  enforced uniformly in `Coord3D::new` — there is currently no mechanism
  to configure this bound per-program; it is a fixed toolchain constant.
- The `q = φ/π` quantum is computed once as a compile-time-evaluable
  expression each time `from_coord`/`to_coord` is called, rather than
  cached as a `const` — this is a negligible performance concern at
  current usage scale (see [Performance](Performance)) but is noted as a
  micro-optimization candidate if profiling ever suggests otherwise.

## 10. Future Improvements

- Conduct the empirical locality study referenced in §6 and
  [Memory Model](Memory-Model) §7 to either substantiate or retire the
  speculative locality hypothesis behind the φ/π quantum choice.
- Investigate configurable quantum granularity (e.g., a hypothetical
  `PRECISION` module directive) as a language feature, allowing programs
  with different spatial-scale requirements to tune addressing resolution
  — noted as an open design question in RFC 0001, not yet drafted as its
  own RFC.
- Consider exposing `Coord3D`'s validation bounds (`MAX_COORD`) as a
  configurable `VmConfig`/`CompileOptions` parameter rather than a fixed
  constant, if use cases requiring larger coordinate ranges emerge.

---

## Footer

**Eye of Horus Wiki** · Page 12 of 20 · *Coordinate System*
Maintained alongside the reference implementation at
[github.com/Ciprian-LocalPulse/Eye-of-Horus](https://github.com/Ciprian-LocalPulse/Eye-of-Horus).
Licensed under Apache-2.0.

**Previous:** [← Memory Model](Memory-Model) · **Next:** [Type System →](Type-System)
