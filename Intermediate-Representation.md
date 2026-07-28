# Intermediate Representation



## 1. Purpose of this page

This page documents Eye of Horus's Mid-level Intermediate Representation
(MIR) and its final serialized form, the bytecode image. It explains why
the project currently uses a single flat instruction set for both purposes
rather than distinct MIR and bytecode formats, walks through every
instruction's semantics, and documents the bytecode's schema-versioning
policy for forward compatibility.

## 2. Why MIR and bytecode currently share a representation

A conventional compiler pipeline often distinguishes a mid-level IR
(tree-like or SSA-form, convenient for optimization passes) from a final
bytecode format (flat, convenient for interpretation). Eye of Horus's
reference implementation currently uses **the same flat instruction
sequence, `Instruction`, for both** — `Mir { instructions: Vec<Instruction>, .. }`
in `eoh-compiler::lower` and `BytecodeImage { instructions: Vec<Instruction>, .. }`
in `eoh-compiler::bytecode` differ only in their surrounding metadata (a
source path, a string pool, a version number), not in the instruction type
itself.

**This is a deliberate, acknowledged simplification, not an oversight.**
It is adequate for the current instruction set's complexity and the
current optimizer's scope (constant folding and dead-code elimination,
both of which operate naturally on a flat sequence — see
[Compiler Architecture](Compiler-Architecture) §6). It becomes a genuine
limitation once optimization passes that benefit from a graph-structured
IR (e.g. common-subexpression elimination, more sophisticated data-flow
analysis) are needed — at that point, splitting MIR and bytecode into
distinct representations, connected by a final lowering pass, is the
anticipated refactor. See §8 Future Improvements.

## 3. The instruction set

```mermaid
classDiagram
    class Instruction {
        <<enumeration>>
        PushFloat(f64)
        PushBool(bool)
        PushStr(u32)
        Load(String)
        Store(String)
        Add
        Sub
        Mul
        Div
        DeclareVertex(String)
        DeclareShape
        EmitPulse
        Call
        Return
        Jump(u32)
        JumpIf(u32)
        Halt
    }
```

| Instruction | Stack effect | Semantics |
|---|---|---|
| `PushFloat(f)` | `-> f` | Push a float constant |
| `PushBool(b)` | `-> b` | Push a bool constant |
| `PushStr(i)` | `-> s` | Push the interned string at pool index `i` |
| `Load(name)` | `-> v` | Load the value bound to `name` from the spatial field, via the vertex table (see [Spatial Execution Model](Spatial-Execution-Model) §6) |
| `Store(name)` | `v ->` | Store the top-of-stack value into the spatial field at `name`'s address |
| `Add` / `Sub` / `Mul` / `Div` | `a b -> r` | Arithmetic; `Div` faults on a zero divisor |
| `DeclareVertex(name)` | `x y z ->` | Bind `name` to coordinate `(x,y,z)` in the vertex table, and initialize its field cell |
| `DeclareShape { name, kind, vertex_count }` | — | Register shape metadata; no field-level effect |
| `EmitPulse { origin, velocity }` | — | Create and register a Higgs pulse (see [Pulse Engine](Pulse-Engine)) |
| `Call { name, argc }` | `a1..aN ->` | Invoke a built-in or user function |
| `Return` | — | Halt the current call frame |
| `Jump(target)` | — | Unconditional jump to instruction index `target` |
| `JumpIf(target)` | `b ->` | Conditional jump; pops a bool, jumps if true |
| `Halt` | — | Stop VM execution entirely |

Every emitted bytecode image is terminated with an implicit `Halt`,
appended by `emit::emit()` regardless of whether the source program ended
with an explicit `RETURN` — this guarantees the VM's dispatch loop always
has a well-defined termination instruction to reach, rather than running
off the end of the instruction vector (which the VM also handles
gracefully — see [Spatial Execution Model](Spatial-Execution-Model) §4 —
but the explicit `Halt` is the intended, documented termination path).

## 4. The bytecode envelope

```rust
pub struct BytecodeImage {
    pub instructions: Vec<Instruction>,
    pub strings: Vec<String>,      // string constant pool
    pub source_path: String,       // for diagnostics
    pub version: u32,               // schema version
}
```

The **string constant pool** deduplicates string literals: `intern()`
checks whether a string is already present before appending, returning the
existing index if so. This is a standard bytecode-format technique,
included here even though the current language surface makes only light
use of string values — anticipating heavier string usage once the standard
library ([Standard Library](Standard-Library)) grows.

## 5. Emission

`emit::emit(mir: &Mir) -> EohResult<BytecodeImage>` is currently a thin
pass: it constructs a fresh `BytecodeImage`, copies every MIR instruction
into it in order, and appends the terminating `Halt`. Given §2's
architecture (MIR and bytecode sharing a representation), there is
currently no instruction-level transformation happening during emission —
the "emission" step's real job today is constructing the envelope
(string pool, source path, version stamp) around an already-finalized
instruction sequence. This will change if/when MIR and bytecode diverge
into distinct representations (§2, §8).

## 6. Schema versioning policy

`BytecodeImage::CURRENT_VERSION` is `1` as of this writing. The policy,
stated explicitly for any future toolchain component that consumes
`.eohbc` files:

> **Any change to the `Instruction` enum's variants, field types, or
> serialized shape that would break deserialization of an existing
> `.eohbc` file must be accompanied by an increment of
> `CURRENT_VERSION`.** Tooling reading a `BytecodeImage` should check the
> `version` field and reject images with an unrecognized version rather
> than attempt best-effort deserialization — silent misinterpretation of a
> stale bytecode format is a worse failure mode than a clear "unsupported
> version" error.

This policy is currently **advisory** — no toolchain component yet
enforces version rejection at load time, since `eoh-vm::run` accepts any
successfully-deserialized `BytecodeImage` regardless of its `version`
field. Enforcing this check is tracked as a near-term hardening item (see
§8).

## 7. A worked example: from source to bytecode

Given the source:

```eoh
VERTEX A -1.0, 2.0, 3.0
```

MIR lowering (see [Compiler Architecture](Compiler-Architecture) §5.1)
produces, before optimization:

```text
PushFloat(0.0)
PushFloat(1.0)
Sub
PushFloat(2.0)
PushFloat(3.0)
DeclareVertex("A")
```

After constant folding (`-O1`), the first three instructions collapse:

```text
PushFloat(-1.0)
PushFloat(2.0)
PushFloat(3.0)
DeclareVertex("A")
```

This exact transformation is verified empirically against the reference
implementation and cited in the project whitepaper, §7 — it is a concrete,
checkable example of the optimizer described in
[Compiler Architecture](Compiler-Architecture) §6 operating correctly on a
representative program fragment.

## 8. Best Practices

- **When adding a new instruction, update the small-step semantics page
  ([Spatial Execution Model](Spatial-Execution-Model) §4) in the same
  change.** An instruction implemented in `Vm::execute` without a
  corresponding formal rule is treated as a documentation defect under this
  project's standards.
- **Bump `CURRENT_VERSION` for any breaking bytecode-schema change**, per
  §6's policy, even though enforcement is not yet automated — the
  discipline of bumping the version number is what makes automating
  enforcement possible later without an audit of undocumented breaking
  changes.
- **Prefer adding new instruction variants over overloading existing
  ones** with new meanings based on argument patterns — the instruction
  set's clarity (one variant, one unambiguous meaning) is worth more than
  the marginal compactness of overloading.

## 9. Implementation Notes

- `BytecodeImage::intern()` performs a linear scan (`position()`) over the
  existing string pool to check for duplicates before appending — this is
  `O(n)` per intern call, acceptable for the current scale of string usage
  in typical Eye of Horus programs, but a candidate for a `HashMap`-backed
  reverse index if string-heavy programs become common (see
  [Performance](Performance)).
- Bytecode images are serialized as pretty-printed JSON (via `serde_json`)
  rather than a compact binary format — this is a deliberate debuggability
  choice for the current pre-alpha stage: `.eohbc` files are meant to be
  directly human-inspectable (`cat file.eohbc`) during development. A more
  compact binary encoding is a natural future optimization once the format
  stabilizes (see §10).

## 10. Future Improvements

- Split MIR and bytecode into genuinely distinct representations once
  optimization passes beyond constant-folding/DCE are added (§2) —
  tracked pending a concrete optimization pass that demonstrates the need
  for a graph-structured intermediate form.
- Enforce `BytecodeImage::version` checking at load time in `eoh-vm::run`
  and `eoh-cli`, rejecting unrecognized versions with a clear error rather
  than best-effort deserialization (§6).
- Consider a compact binary bytecode encoding (e.g. via `bincode`) as an
  alternative to JSON for release builds, while retaining JSON as a
  `--debug-format` option for development — balancing the debuggability
  benefit described in §9 against eventual performance needs
  ([Performance](Performance)).
- Add a `HashMap`-backed reverse index to `BytecodeImage::intern()` if
  profiling shows the current linear scan matters in practice (§9).

---

## Footer

**Eye of Horus Wiki** · Page 9 of 20 · *Intermediate Representation*
Maintained alongside the reference implementation at
[github.com/Ciprian-LocalPulse/Eye-of-Horus](https://github.com/Ciprian-LocalPulse/Eye-of-Horus).
Licensed under Apache-2.0.

**Previous:** [← Abstract Spatial Syntax Tree](Abstract-Spatial-Syntax-Tree) · **Next:** [Pulse Engine →](Pulse-Engine)
