# Pulse Engine


## 1. Purpose of this page, and an explicit non-claim

This page is the canonical reference for the Higgs-pulse activation model —
the mechanism that most distinguishes Eye of Horus from conventional
languages. Before anything else, one clarification the project considers
important enough to repeat on this specific page rather than trust readers
to have absorbed from elsewhere:

> **"Higgs pulse" is a naming metaphor, not a physics claim.** The name is
> borrowed from the Higgs field of the Standard Model of particle physics
> — a field that permeates space and with which other particles interact
> to acquire mass — because it is an evocative, memorable image for "a
> field that activates other things on contact." Eye of Horus's pulse
> model is a simulated, purely computational construct implemented in
> ordinary Rust code (`eoh_core::pulse`). It does not model, approximate,
> or have any bearing on the physical Higgs mechanism. Any resemblance
> begins and ends at the metaphor.

With that stated plainly, the remainder of this page describes the actual
computational model in full technical detail.

## 2. What a pulse is, structurally

```rust
pub struct Pulse {
    pub origin: Coord3D,        // where the pulse originates
    pub velocity: f64,          // spatial units per simulation tick
    pub direction: PulseVector, // zero vector = isotropic (see Section 6)
    pub birth_tick: u64,        // simulation tick at which the pulse was created
}
```

A pulse is created by the `PULSE_HIGGS origin, v=velocity` declaration
(see [Language Concepts](Language-Concepts) §3.5), compiled to a single
`EmitPulse { origin, velocity }` bytecode instruction (see
[Intermediate Representation](Intermediate-Representation) §3), and
registered into the VM's `ActivationField` — a simple `Vec<Pulse>` — at
execution time.

## 3. The radius and activation functions

Given a pulse `p` with `birth_tick = b` and `velocity = v`, its wavefront
radius at simulation tick `t` is:

```
radius(p, t) = max(0, t − b) · v
```

A spatial point `x` is **activated** by `p` at tick `t` if:

```
activates(p, x, t)  ⟺  ‖p.origin − x‖₂ ≤ radius(p, t)
```

This is restated here for self-containedness; the fully formal treatment,
including the proof of the monotonicity property below, lives in
[Spatial Execution Model](Spatial-Execution-Model) §3.

## 4. Visualizing wavefront expansion

```mermaid
graph TD
    subgraph "t = 0"
        O0["origin\n(radius = 0)"]
    end
    subgraph "t = 1"
        O1["origin"] -.radius = v.-> R1(("wavefront\nsphere"))
    end
    subgraph "t = 2"
        O2["origin"] -.radius = 2v.-> R2(("larger\nwavefront"))
    end
```

ASCII cross-section, showing the wavefront's 2-D cross-section growing
outward over three ticks (velocity = 1 unit/tick), with a target vertex `B`
at distance 2.5 from the origin:

```text
t=0:        t=1:            t=2:                t=3:
  .           .                .                    .
  O           O   *r=1*        O    *r=2*            O      *r=3*
              (B not yet       (B not yet         B*  (B now
               reached)          reached)              activated:
                                                        2.5 <= 3)
```

`B`, at distance 2.5, becomes activated at `t = 3` (the smallest integer
tick where `radius(p,t) = t · 1.0 ≥ 2.5`), consistent with the discrete-tick
model described in [Spatial Execution Model](Spatial-Execution-Model) §4.

## 5. The monotonicity property, and what it means practically

**Proposition** (restated from [Spatial Execution Model](Spatial-Execution-Model) §3.1):
for a fixed pulse and point, once activated, always activated — for all
later ticks, provided `velocity ≥ 0`.

**Practical consequence:** Eye of Horus's activation semantics are
currently "sticky" or "monotonic": there is no way, in the current
language, to express a pulse whose effect *wanes* — a shape reached by a
wavefront stays reachable (in the activation sense) for the remainder of
the simulation run. This is analogous to a one-way latch, not a
transient trigger.

**Why this matters for program design:** if you are modeling a scenario
where you conceptually want "only briefly activated" behavior (e.g., a
pulse that should trigger something and then have that trigger "expire"),
the current pulse model cannot express this directly — you would need to
build such behavior on top of the activation primitive (e.g., checking a
separately-tracked tick count against the activation event), rather than
relying on any built-in pulse decay.

## 6. Isotropic vs. directional pulses

`PulseVector` has a `dx, dy, dz` representation, with a designated
`ISOTROPIC` constant (`{0,0,0}`), and supports `magnitude()` and
`normalised()` operations. **However, the current VM only ever constructs
isotropic pulses** — `Vm::execute`'s `EmitPulse` handler always sets
`direction: PulseVector::ISOTROPIC` regardless of any richer directional
information that might, in principle, be attached.

This means the `PulseVector` type is, as of this writing, **partially
speculative infrastructure**: it is fully implemented and unit-tested at
the `eoh-core` level (magnitude, normalization), but not yet load-bearing
in the language's actual pulse-emission semantics. This is stated
explicitly here so that a reader inspecting `eoh-core::pulse::PulseVector`
does not conclude directional pulses are a usable language feature today.

**Planned extension (not yet an RFC):** a future `PULSE_HIGGS origin,
v=velocity, dir=(dx,dy,dz)` syntax could specialize the activation
predicate to a cone or half-space rather than a full sphere, using the
already-implemented `normalised()` direction vector. This would be a
grammar change requiring an RFC per the process in
[Contributing](Contributing) §3, and is listed here as a documented
research direction, not a committed roadmap item.

## 7. Multiple simultaneous pulses: the activation field

```rust
pub struct ActivationField {
    pub pulses: Vec<Pulse>,
}

impl ActivationField {
    pub fn is_active(&self, point: &Coord3D, tick: u64) -> bool {
        self.pulses.iter().any(|p| p.activates(point, tick))
    }
}
```

The activation field's semantics are a **logical union**: a point is active
if *any* pulse in the field activates it. There is no interference,
cancellation, or superposition modeling between multiple pulses — this is
a deliberate simplification distinct from the physical wave phenomena the
"pulse" metaphor might suggest (see §1's explicit non-claim). Two pulses
emitted from different origins simply each independently contribute
activation coverage to the union; they do not combine, cancel, or interact
with each other in any way.

## 8. Worked timing table

For the canonical tetrahedron example (see
[Getting Started](Getting-Started) §5, [Spatial Execution Model](Spatial-Execution-Model) §3.2):
vertex `A` at `(1,1,1)`, target vertices `B`, `C`, `D` each at distance
`2√2 ≈ 2.828` from `A`, pulse velocity `v = φ ≈ 1.618`.

| Tick `t` | `radius(p,t)` | `B`, `C`, `D` activated? |
|---|---|---|
| 0 | 0.000 | No |
| 1 | 1.618 | No (2.828 > 1.618) |
| 2 | 3.236 | **Yes** (2.828 ≤ 3.236) |
| 3+ | ≥ 4.854 | Yes (monotonicity, §5) |

This table is directly checkable by running
`eoh run examples/01_tetrahedron.eoh` and inspecting the VM's reported tick
count against this computation.

## 9. Best Practices

- **Choose pulse velocities deliberately, not arbitrarily.** Since
  activation timing is entirely determined by `distance / velocity`, a
  program's observable behavior (which shapes activate when) is a direct
  function of your velocity choice — treat it as a meaningful parameter,
  not a cosmetic one.
- **Do not assume pulses can be "cancelled" or "shrunk."** Given §5's
  monotonicity property, any program logic that depends on an activation
  later becoming inactive needs to be built explicitly (e.g., via
  separate tick-based bookkeeping), not assumed as built-in pulse
  behavior.
- **Treat `PulseVector`'s directional fields as not-yet-usable** (§6) when
  reading `eoh-core` source code — their presence in the struct does not
  imply directional pulse emission is a working language feature.

## 10. Implementation Notes

- `Pulse::radius_at` uses `saturating_sub` for `tick.saturating_sub(self.birth_tick)`,
  guarding against a hypothetical (currently unreachable in practice, given
  monotonic tick advancement) case where `tick < birth_tick` — this
  produces a radius of `0.0` rather than panicking on integer underflow,
  consistent with the project's no-`unsafe`, no-panic-in-library-code
  discipline (see [Project Architecture](Project-Architecture) §2.3).
- `ActivationField::is_active` is `O(pulses)` per query — for the current
  scale of typical Eye of Horus programs (a handful of pulses per module)
  this is not a performance concern; see
  [Performance](Performance) for the project's general stance on
  benchmarking before optimizing.

## 11. Future Improvements

- Specify and implement directional/conical pulse activation, exercising
  the already-built `PulseVector::normalised()` machinery (§6), pending an
  RFC.
- Investigate bounded-duration ("decaying") pulses as a relaxation of the
  monotonicity property (§5) — this is explicitly framed as a *relaxation*
  requiring careful semantic redesign, not a straightforward addition,
  since it would change the fundamental "once activated, always activated"
  invariant that current and future language reasoning may come to rely
  on.
- Explore pulse interference/cancellation models (§7) as a research
  question, situating Eye of Horus's activation field closer to an actual
  wave-superposition model — noted explicitly as speculative and
  unscheduled.

---

## Footer

**Eye of Horus Wiki** · Page 10 of 20 · *Pulse Engine*
Maintained alongside the reference implementation at
[github.com/Ciprian-LocalPulse/Eye-of-Horus](https://github.com/Ciprian-LocalPulse/Eye-of-Horus).
Licensed under Apache-2.0.

**Previous:** [← Intermediate Representation](Intermediate-Representation) · **Next:** [Memory Model →](Memory-Model)
