# Standard Library



## 1. Purpose of this page

This page documents `eoh-stdlib`, the crate providing built-in geometric,
mathematical, and spatial-query functions. It also states plainly how
these functions relate to the *language* — an important distinction
covered in §2, since the current standard library is a **Rust-level
utility crate**, not yet wired into the `.eoh` language as callable
built-in functions from source programs.

## 2. Current integration status: library-level, not language-level

`eoh-stdlib` is fully implemented and unit-tested at the Rust level — every
function described below has passing tests. However, **no `.eoh` source
program can currently call these functions by name** (e.g., there is no
working `centroid(A, B, C)` call resolvable from Eye of Horus source
text). The VM's `Call` instruction (see
[Intermediate Representation](Intermediate-Representation) §3) currently
recognizes exactly one built-in name, `"print"` (see
[Spatial Execution Model](Spatial-Execution-Model) §4's `Call` handler) —
`eoh-stdlib`'s functions are not yet registered into that dispatch table.

This means `eoh-stdlib` today serves two purposes: (a) it is directly
usable by Rust code that embeds or extends the toolchain (e.g., a future
visualization tool wanting to compute a shape's centroid), and (b) it is
the designed *target* for the eventual language-level built-in function
registry once that wiring is implemented. Both purposes are legitimate and
intentional; neither should be confused with "these functions are
currently callable from `.eoh` programs," which they are not.

## 3. Module organization

```mermaid
graph TD
    STD["eoh-stdlib"] --> GEO["geometry\ncentroid, bounding_box,\nsurface_area_tetra"]
    STD --> MATH["math\nlerp, clamp, golden_angle,\nfibonacci_sphere"]
    STD --> SPA["spatial\nnearest_vertex,\nvertices_within_radius"]
```

## 4. `geometry` module

| Function | Signature | Behavior |
|---|---|---|
| `centroid` | `fn(&[Coord3D]) -> Option<Coord3D>` | Arithmetic mean position; `None` for an empty slice |
| `bounding_box` | `fn(&[Coord3D]) -> Option<(Coord3D, Coord3D)>` | Axis-aligned min/max corners; `None` for an empty slice |
| `surface_area_tetra` | `fn(&Coord3D, &Coord3D, &Coord3D, &Coord3D) -> f64` | Sum of four triangular face areas via the cross-product formula |

`surface_area_tetra`'s implementation computes each face's area as half
the magnitude of the cross product of two edge vectors — a standard
computational-geometry technique, implemented directly rather than via an
external geometry crate, consistent with the project's minimal-dependency
philosophy for `eoh-core`-adjacent code (see
[Design Principles](Design-Principles) §2).

## 5. `math` module

| Function | Signature | Behavior |
|---|---|---|
| `lerp` | `fn(f64, f64, f64) -> f64` | Linear interpolation: `a + t*(b-a)` |
| `clamp` | `fn(f64, f64, f64) -> f64` | Clamps a value to `[lo, hi]` |
| `golden_angle` | `fn() -> f64` | Returns `2π(2-φ)` radians — the angle used for optimal spiral point distributions |
| `fibonacci_sphere` | `fn(u32, u32) -> (f64, f64, f64)` | Maps index `n` of `total` points to a unit-sphere position via the Fibonacci lattice construction |

`fibonacci_sphere` is directly unit-tested for the invariant that its
output always lies on the unit sphere (`x²+y²+z² = 1`, within floating-point
tolerance) — this is the same golden-angle spiral construction commonly
used in computer graphics for even point distribution on a sphere (e.g.,
sunflower-seed-pattern sampling), included here as a reusable primitive
for any future Eye of Horus program or tool needing evenly distributed
sphere points (such as generating `SHAPE_ICOSA`-adjacent test geometry).

## 6. `spatial` module

| Function | Signature | Behavior |
|---|---|---|
| `nearest_vertex` | `fn(&Coord3D, &[Coord3D]) -> Option<&Coord3D>` | Linear-scan nearest-neighbor search |
| `vertices_within_radius` | `fn(&Coord3D, &[Coord3D], f64) -> Vec<&Coord3D>` | Linear-scan radius query |

Both functions are implemented as straightforward `O(n)` linear scans over
a candidate slice — there is no spatial-indexing acceleration structure
(k-d tree, octree, or similar) backing these queries. This is an
intentional simplicity choice for the current scale of typical Eye of
Horus programs; see [Performance](Performance) §5 for when this would
become a genuine bottleneck and what the natural upgrade path looks like.

## 7. Relationship to `eoh-core`'s own geometric methods

A natural question: why do `Coord3D::distance` and `Coord3D::midpoint`
live in `eoh-core` (see [Coordinate System](Coordinate-System) §7) while
`centroid` and `bounding_box` live in `eoh-stdlib`? The dividing line is
deliberate:

> **`eoh-core` contains only operations needed by the core language
> pipeline itself** (the VM's pulse-activation distance check needs
> `distance`; nothing in the compiler/VM pipeline needs `centroid`).
> **`eoh-stdlib` contains everything else** — useful geometric and
> mathematical operations that a program or tool *might* want, but that
> the language's own execution semantics do not depend on.

This mirrors the layering rationale in
[Project Architecture](Project-Architecture) §2.1 (independent
testability) and keeps `eoh-core`'s dependency-free status (§3 of that
page) intact — `eoh-stdlib` is free to grow richer geometric utilities
without ever risking a dependency cycle back into the pipeline's
foundational crate.

## 8. Best Practices

- **Do not write `.eoh` example programs assuming stdlib functions are
  callable by name** (§2) — any example intending to demonstrate
  `centroid` or similar functionality should currently do so at the Rust
  level (e.g., in a test or embedding scenario), not as `.eoh` source text,
  until the language-level registry (§9) is implemented.
- **When adding a new stdlib function, ask whether it belongs in
  `eoh-core` or `eoh-stdlib`** using the dividing line in §7 — "does the
  VM's own execution semantics need this" is the deciding question, not
  "is this geometry-related."
- **Keep stdlib functions pure and allocation-light** where practical
  (returning references or `Option`/`Vec` of references rather than owned
  clones, as `nearest_vertex` and `vertices_within_radius` already do) —
  this keeps the library usable in performance-sensitive embedding
  contexts even before the language-level call path exists.

## 9. Implementation Notes

- `eoh-stdlib` depends on both `eoh-core` and `eoh-vm` (see
  [Project Architecture](Project-Architecture) §3's dependency diagram) —
  the `eoh-vm` dependency exists in anticipation of the eventual built-in
  function registry needing to interoperate with `Vm`'s `Value` type and
  `Call` dispatch mechanism, even though that wiring does not exist yet.
- All three modules (`geometry`, `math`, `spatial`) are re-exported at the
  crate root (`pub use geometry::{...}`, etc.) for ergonomic access from
  Rust consumers — a `.eoh`-level built-in registry, once implemented,
  would most naturally consume these same re-exported paths.

## 10. Future Improvements

- Implement a built-in function registry connecting `.eoh` source-level
  `Call` expressions to `eoh-stdlib` functions by name — this is the
  single most impactful pending item on this page, since it is what would
  make the entire crate actually usable from the language rather than only
  from Rust. Tracked informally; not yet a numbered roadmap phase item, and
  worth an RFC given it touches the `Call` instruction's dispatch
  semantics (see [Intermediate Representation](Intermediate-Representation) §3).
- Add spatial-indexing acceleration (k-d tree or octree) as an alternative
  backend for `nearest_vertex`/`vertices_within_radius` once profiling
  ([Performance](Performance)) demonstrates the current linear scan is a
  bottleneck for realistic program sizes.
- Expand the `math` module with additional geometric-distribution
  primitives (e.g., Poisson-disk sampling) if future shape-generation use
  cases demand them — noted as a plausible extension, not a committed one.

---

## Footer

**Eye of Horus Wiki** · Page 14 of 20 · *Standard Library*
Maintained alongside the reference implementation at
[github.com/Ciprian-LocalPulse/Eye-of-Horus](https://github.com/Ciprian-LocalPulse/Eye-of-Horus).
Licensed under Apache-2.0.

**Previous:** [← Type System](Type-System) · **Next:** [Repository Structure →](Repository-Structure)
