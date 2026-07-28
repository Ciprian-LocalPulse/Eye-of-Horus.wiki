# Spatial Execution Model

> **Navigation:** [[Home](https://claude.ai/chat/Home)](Home) · [[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started) · [[Language Concepts](https://claude.ai/chat/Language-Concepts)](Language-Concepts) · [[Project Architecture](https://claude.ai/chat/Project-Architecture)](Project-Architecture) · Spatial Execution Model · [[Compiler Architecture](https://claude.ai/chat/Compiler-Architecture)](Compiler-Architecture) · [[Parser Design](https://claude.ai/chat/Parser-Design)](Parser-Design) · [[Abstract Spatial Syntax Tree](https://claude.ai/chat/Abstract-Spatial-Syntax-Tree)](Abstract-Spatial-Syntax-Tree) · [[Intermediate Representation](https://claude.ai/chat/Intermediate-Representation)](Intermediate-Representation) · [[Pulse Engine](https://claude.ai/chat/Pulse-Engine)](Pulse-Engine) · [[Memory Model](https://claude.ai/chat/Memory-Model)](Memory-Model) · [[Coordinate System](https://claude.ai/chat/Coordinate-System)](Coordinate-System) · [[Type System](https://claude.ai/chat/Type-System)](Type-System) · [[Standard Library](https://claude.ai/chat/Standard-Library)](Standard-Library) · [[Repository Structure](https://claude.ai/chat/Repository-Structure)](Repository-Structure) · [[Design Principles](https://claude.ai/chat/Design-Principles)](Design-Principles) · [[Performance](https://claude.ai/chat/Performance)](Performance) · [[Contributing](https://claude.ai/chat/Contributing)](Contributing) · [[FAQ](https://claude.ai/chat/FAQ)](FAQ) · [[Glossary](https://claude.ai/chat/Glossary)](Glossary)

---

## 1. Purpose of this page

This page gives the formal operational semantics of Eye of Horus's
execution model — the small-step reduction rules that define, precisely,
what a VM configuration is and how it evolves one instruction at a time.
This is the most theoretically dense page in the wiki; it assumes
familiarity with structured operational semantics (SOS) notation at the
level of an introductory programming-languages course, though the notation
is kept as lightweight as possible. Readers who want the conceptual,
non-formal version should read [[Language Concepts](https://claude.ai/chat/Language-Concepts)](Language-Concepts) §3.6
first.

This page is a wiki-native elaboration of `spec/SEMANTICS.md` in the
repository; where the two differ, `spec/SEMANTICS.md` is authoritative, and
this page should be corrected to match.

## 2. Machine configuration

A VM configuration is a five-tuple:

```
Config ::= ⟨IP, Stack, Field, Pulses, tick⟩

where
  IP     ∈ ℕ                       (instruction pointer)
  Stack  ∈ Value*                  (operand stack)
  Field  : Addr ⇀ Value            (partial map — the spatial store)
  Pulses ⊆ Pulse                   (the live activation field)
  tick   ∈ ℕ                       (simulation tick counter)
```

with value and pulse domains:

```
Value ::= Float(f) | Bool(b) | Str(s) | Coord(c) | Unit
Pulse ::= ⟨origin: Coord, velocity: ℝ, birth: ℕ⟩
Addr  ∈ ℤ³                         (phi-pi lattice address — see Coordinate System)
```

This directly mirrors the reference implementation's `eoh_vm::vm::Vm`
struct fields (`ip`, `stack`, `field`, `activation`, `tick`), plus an
auxiliary `vertices : Name ⇀ Coord` table used to resolve vertex names to
positions — formalized separately in §6.

## 3. The activation predicate

Given a pulse `p = ⟨o, v, b⟩` and the current tick `t`, define the
wavefront radius:

```
radius(p, t) = max(0, t − b) · v
```

and the activation predicate:

```
activates(p, point, t)  ⟺  ‖o − point‖₂ ≤ radius(p, t)
```

The activation field as a whole activates a point if *any* live pulse does:

```
active(Pulses, point, t)  ⟺  ∃ p ∈ Pulses. activates(p, point, t)
```

### 3.1 Monotonicity

**Proposition.** For fixed `p` and point `x`, if `activates(p, x, t)` holds
for some `t`, it holds for all `t' ≥ t`, provided `velocity ≥ 0`.

*Proof.* `radius(p, ·)` is an affine, non-decreasing function of
`max(0, t−b)`, which is itself non-decreasing in `t`. `activates` is a
fixed threshold test against this non-decreasing quantity, so once
satisfied, it remains satisfied for all larger `t`. ∎

This gives the system a **monotonic "unlocking" semantics**: once a pulse
reaches a point, that point stays reachable for the rest of the simulation
run under the current (v0.1) semantics. This is a deliberate simplification
— see [[Pulse Engine](https://claude.ai/chat/Pulse-Engine)](Pulse-Engine) §5 for discussion of bounded-duration
pulses as a future relaxation, and why that relaxation is *not* assumed by
default.

### 3.2 Worked numeric example

Take the tetrahedron example from [[Getting Started](https://claude.ai/chat/Getting-Started)](Getting-Started) §5:
vertex `A` at `(1,1,1)`, vertex `B` at `(1,−1,−1)`, pulse velocity
`v = φ ≈ 1.618`, birth tick `b = 0`.

```
‖A − B‖₂ = √[(1−1)² + (1−(−1))² + (1−(−1))²] = √8 = 2√2 ≈ 2.828

radius(p, t) = t · 1.618

activates(p, B, t)  ⟺  2.828 ≤ 1.618 t  ⟺  t ≥ 1.748
```

So `B` (and by the tetrahedron's symmetry, `C` and `D` as well) becomes
activated starting at tick `⌈1.748⌉ = 2`, since ticks are discrete integers
in the reference VM.

## 4. Small-step reduction rules

We write `⟨IP, S, F, Φ, t⟩ → ⟨IP', S', F', Φ', t'⟩` for one VM step. Every
rule implicitly sets `t' = t+1` — the reference implementation advances the
tick counter once per *dispatched instruction*, which conflates "simulation
time" with "instruction count." This is flagged explicitly as a known
simplification in §7.

**PushFloat**
```
image[IP] = PushFloat(f)
────────────────────────────────────────────
⟨IP, S, F, Φ, t⟩ → ⟨IP+1, f::S, F, Φ, t+1⟩
```

**Arithmetic** (Add shown; Sub/Mul follow identically with `−`/`×`)
```
image[IP] = Add     S = a::b::S'
──────────────────────────────────────────────────
⟨IP, S, F, Φ, t⟩ → ⟨IP+1, (a+b)::S', F, Φ, t+1⟩
```

**Division** (partial — undefined, and hence a VM fault, at zero divisor)
```
image[IP] = Div     S = a::b::S'     b ≠ 0
──────────────────────────────────────────────────
⟨IP, S, F, Φ, t⟩ → ⟨IP+1, (a/b)::S', F, Φ, t+1⟩

image[IP] = Div     S = a::0::S'
──────────────────────────────────────────────────
⟨IP, S, F, Φ, t⟩ → 𝐟𝐚𝐮𝐥𝐭(DivisionByZero)
```

**DeclareVertex**
```
image[IP] = DeclareVertex(n)     S = x::y::z::S'     c = (x,y,z) valid
────────────────────────────────────────────────────────────────────────
⟨IP, S, F, Φ, t⟩ → ⟨IP+1, S', F[α(c) ↦ Unit], Φ, t+1⟩,   vertices[n] := c
```

where `α : Coord → Addr` is the phi-pi addressing function defined in
[[Coordinate System](https://claude.ai/chat/Coordinate-System)](Coordinate-System) §2, and "valid" means the coordinate
passes the finiteness and magnitude checks in
[[Type System](https://claude.ai/chat/Type-System)](Type-System) §2.

**Store / Load**
```
image[IP] = Store(n)     S = v::S'     c = vertices.get(n, ORIGIN)
────────────────────────────────────────────────────────────────────
⟨IP, S, F, Φ, t⟩ → ⟨IP+1, S', F[α(c) ↦ v], Φ, t+1⟩

image[IP] = Load(n)     c = vertices.get(n, ORIGIN)     v = F(α(c), default=Unit)
────────────────────────────────────────────────────────────────────────────────
⟨IP, S, F, Φ, t⟩ → ⟨IP+1, v::S, F, Φ, t+1⟩
```

**EmitPulse**
```
image[IP] = EmitPulse{origin: n, velocity: v}     c = vertices.get(n, ORIGIN)
─────────────────────────────────────────────────────────────────────────
⟨IP, S, F, Φ, t⟩ → ⟨IP+1, S, F, Φ ∪ {⟨c, v, t⟩}, t+1⟩
```

**Halt**
```
image[IP] = Halt
────────────────────────────────────────────
⟨IP, S, F, Φ, t⟩ → ⟨HALT, S, F, Φ, t⟩     (terminal configuration)
```

## 5. Instruction dispatch, as a diagram

```mermaid
stateDiagram-v2
    [*] --> Fetch
    Fetch --> Decode
    Decode --> PushConst: PushFloat/PushBool/PushStr
    Decode --> Arithmetic: Add/Sub/Mul/Div
    Decode --> SpatialOp: Load/Store/DeclareVertex
    Decode --> PulseOp: EmitPulse
    Decode --> ControlFlow: Jump/JumpIf/Call/Return
    Decode --> Terminal: Halt

    PushConst --> Fetch: tick += 1
    Arithmetic --> Fetch: tick += 1
    SpatialOp --> Fetch: tick += 1
    PulseOp --> Fetch: tick += 1
    ControlFlow --> Fetch: tick += 1
    Terminal --> [*]
```

This maps directly to the `match instr { ... }` dispatch loop inside
`Vm::execute()` in `eoh-vm/src/vm.rs` — every instruction variant handled
in that `match` corresponds to exactly one transition in this diagram.

## 6. The auxiliary vertex table

The formal rules in §4 reference `vertices : Name ⇀ Coord`, an auxiliary
mapping maintained alongside the spatial field `F`. This corresponds
directly to the reference implementation's
`HashMap<String, Coord3D>` field on the `Vm` struct. It exists because
`Load`/`Store`/`EmitPulse` instructions refer to vertices *by name*
(`String`), while the spatial field `F` is addressed by *quantized
position* (`PhiPiAddress`) — the vertex table is the bridge between the two.

## 7. Known semantic gaps (stated explicitly)

Consistent with the project's documentation discipline
([[Design Principles](https://claude.ai/chat/Design-Principles)](Design-Principles) §1), the following rough edges are
named here rather than glossed over:

- **Unbound-name fallback to origin.** If `Load(n)` or `Store(n)` is
  executed for a name `n` not present in `vertices`, the reference VM
  currently resolves its address as `α(Coord::ORIGIN)` rather than raising
  a runtime fault. This is very likely *not* the semantics a mature
  language should have, since it means a typo'd or forgotten `LET` target
  silently aliases the origin cell instead of failing loudly. This is
  tracked as a Roadmap Phase 1 item: "strict unbound-name faulting."
- **Tick/instruction conflation.** As noted in §4, one VM step always
  advances `tick` by exactly one, meaning "simulation time" and "number of
  bytecode instructions executed" are currently the same quantity. A more
  physically motivated model would likely decouple these — e.g., letting
  pulse-radius time advance independently of instruction dispatch rate —
  but doing so is nontrivial and unexplored.
- **No confluence or termination proof.** Once `LOOP`/`JumpIf` are wired
  into dispatch (currently they parse but are largely inert — see
  [[Type System](https://claude.ai/chat/Type-System)](Type-System) §6), no formal guarantee is offered, or even
  conjectured, about termination or confluence of Eye of Horus programs.
  This is an explicit open problem, not a claimed result.

## 8. Best Practices

- **When implementing a new instruction, add its small-step rule to this
  page in the same pull request** that adds it to `Vm::execute()` — an
  implemented instruction without a corresponding formal rule is
  considered a documentation defect under this project's standards (see
  [[Design Principles](https://claude.ai/chat/Design-Principles)](Design-Principles) §1).
- **Reason about pulse timing using the closed-form `radius(p,t)` formula**
  (§3) rather than by mentally simulating tick-by-tick — the closed form is
  exact and avoids off-by-one errors that are easy to make when reasoning
  informally about discrete tick advancement.
- **Treat the monotonicity property (§3.1) as an invariant your test cases
  can rely on** — a shape, once activated, cannot become "un-activated"
  later in the same run under the current semantics. Tests that assume
  otherwise indicate either a misunderstanding of the model or a genuine
  bug worth reporting.

## 9. Implementation Notes

- The dispatch loop's instruction match arms are implemented in
  `eoh-vm/src/vm.rs::Vm::execute`, and each arm is covered by at least one
  unit test in the same file's `#[cfg(test)] mod tests` block (e.g.
  `push_and_add`, `division_by_zero_raises_error`,
  `pulse_emitted_and_activates`).
- `VmConfig::max_ticks` (default 1,000,000) provides a hard upper bound on
  execution length, guarding against non-terminating programs consuming
  unbounded resources — this is a pragmatic safety valve, not a
  theoretical termination guarantee (see §7).
- The operand stack has a configurable maximum depth
  (`VmConfig::stack_depth`, default 4096); exceeding it raises
  `EohError::Runtime("operand stack overflow")` rather than causing
  undefined behavior, consistent with the project's no-`unsafe` policy
  ([[Project Architecture](https://claude.ai/chat/Project-Architecture)](Project-Architecture) §2.3).

## 10. Future Improvements

- Decouple simulation-time advancement from instruction-dispatch count
  (§7), giving pulse propagation a physically cleaner timing model
  independent of program structure.
- Formalize and implement strict unbound-name faulting (§7), removing the
  origin-fallback behavior, once a decision is made (via RFC) on the
  desired error-reporting semantics.
- Once control flow is wired into dispatch (Roadmap Phase 1), extend this
  page with small-step rules for `Jump`, `JumpIf`, `Call`, and `Return`,
  and begin formal investigation of the Turing-completeness question (see
  [[FAQ](https://claude.ai/chat/FAQ)](FAQ) and [[Type System](https://claude.ai/chat/Type-System)](Type-System) §6).

---

## Footer

**Eye of Horus Wiki** · Page 5 of 20 · *Spatial Execution Model*
Maintained alongside the reference implementation at
[[github.com/Ciprian-LocalPulse/Eye-of-Horus](https://github.com/Ciprian-LocalPulse/Eye-of-Horus)](https://github.com/Ciprian-LocalPulse/Eye-of-Horus).
Licensed under Apache-2.0.

**Previous:** [[← Project Architecture](https://claude.ai/chat/Project-Architecture)](Project-Architecture) · **Next:** [[Compiler Architecture →](https://claude.ai/chat/Compiler-Architecture)](Compiler-Architecture)