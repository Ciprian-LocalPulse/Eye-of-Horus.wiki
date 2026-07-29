# Performance


## 1. Purpose of this page, and a direct statement of scope

This page states, plainly, what is and is not currently known about Eye of
Horus's performance characteristics. Consistent with
[Design Principles](Design-Principles) §2's status discipline, this page
makes **no comparative performance claims** against any other language or
runtime, because no such benchmark has been conducted. What follows is a
description of the implementation's current complexity characteristics
(where they are straightforward to state analytically), the project's
benchmarking methodology bar for any future claim, and the specific open
performance questions the project is aware of.

## 2. Why no benchmarks exist yet

Per [Vision](https://github.com/Ciprian-LocalPulse/Eye-of-Horus/blob/main/VISION.md) §4
and [Design Principles](Design-Principles) §4, the project's discipline is
to establish a correct, well-tested executable core before optimizing it.
Benchmarking a system whose instruction set, type system, and control-flow
support are still actively changing (see [Type System](Type-System) §6)
would produce numbers that are not meaningfully comparable across the
system's own future revisions, let alone against external systems. The
project's stated position is: **benchmark once the core stabilizes, not
before** — premature benchmarking risks anchoring expectations on numbers
that will be obsolete within a development cycle.

## 3. What "stabilizes" means as a benchmarking trigger

Concretely, the project considers benchmarking appropriate once:

- Control flow (`IF`/`LOOP`) is lowered to executable bytecode (Roadmap
  Phase 1), since a meaningful workload benchmark needs loops.
- The unbound-name fallback issue ([Memory Model](Memory-Model) §5) is
  resolved, since its presence makes multi-binding programs behave in
  ways that would confound a fair storage-performance comparison.
- At least one realistic, non-trivial example program exists that
  exercises the full pipeline meaningfully (beyond the current
  declaration-and-arithmetic-focused examples in
  [Repository Structure](Repository-Structure) §7).

## 4. Analytically known complexity characteristics

Some complexity properties can be stated directly from the implementation
without requiring wall-clock benchmarking, and are documented here for
transparency:

| Operation | Complexity | Source |
|---|---|---|
| `SpatialField::read`/`write` | `O(1)` amortized (backed by `HashMap`) | [Memory Model](Memory-Model) §3 |
| `ActivationField::is_active` | `O(p)` where `p` = number of live pulses | [Pulse Engine](Pulse-Engine) §10 |
| `nearest_vertex`, `vertices_within_radius` | `O(n)` where `n` = candidate count (linear scan, no spatial index) | [Standard Library](Standard-Library) §6 |
| `BytecodeImage::intern` | `O(k)` where `k` = current string pool size (linear scan for deduplication) | [Intermediate Representation](Intermediate-Representation) §9 |
| Constant folding pass | `O(m)` where `m` = instruction count (single forward scan with a fixed 3-instruction window) | [Compiler Architecture](Compiler-Architecture) §6 |
| VM dispatch loop | `O(1)` per instruction (excluding the operations above), bounded overall by `VmConfig::max_ticks` | [Spatial Execution Model](Spatial-Execution-Model) §9 |

None of these are surprising or novel complexity results — they follow
directly from the straightforward data-structure choices described
throughout this wiki (a `HashMap`-backed field, `Vec`-backed pulse lists,
linear-scan stdlib queries). They are tabulated here as a single
reference point rather than requiring a reader to reconstruct them from
each subsystem's own page.

## 5. Known future bottlenecks (identified, not yet measured)

Two specific concerns are flagged as **plausible** future bottlenecks,
explicitly distinguished from confirmed ones:

- **Linear-scan spatial queries** ([Standard Library](Standard-Library) §6):
  `nearest_vertex` and `vertices_within_radius` will degrade linearly with
  candidate-set size. For the small vertex counts typical of current
  example programs (single-digit to low-double-digit vertices), this is
  almost certainly immaterial; it would only become a genuine concern for
  programs with hundreds or thousands of vertices, a scale the language
  has not yet been exercised at.
- **String-pool linear deduplication scan** ([Intermediate Representation](Intermediate-Representation) §9):
  similarly immaterial at current typical string-literal counts per
  program, plausible to matter for string-heavy programs once the
  standard library is wired into the language (§9 of that page) and
  string manipulation becomes more common.

## 6. The locality benchmark this page is waiting on

The single most consequential open performance question in the entire
project, cross-referenced from [Memory Model](Memory-Model) §7 and
[Coordinate System](Coordinate-System) §6, is:

> **Does the phi-pi addressing scheme's φ-derived quantization constant
> provide any measurable storage-locality or lookup-performance benefit
> over a simpler quantization constant, for realistic Eye of Horus
> programs?**

This question is answerable, in principle, with a straightforward
experiment design: generate representative sets of `Coord3D` values
(clustered, uniformly random, and grid-aligned distributions), address them
under both the current `q = φ/π` quantum and a simple baseline (e.g.
`q = 1.0`), and measure resulting `HashMap` collision rates and/or cache
behavior under repeated access patterns. **This experiment has not yet
been run.** Until it is, no claim about the φ/π constant's practical
benefit — positive or negative — should be made anywhere in the project's
documentation; where such a claim currently appears (e.g. in the
whitepaper's discussion of the locality hypothesis), it is explicitly
hedged as speculative for exactly this reason.

## 7. The project's benchmarking methodology bar

Any future performance claim published under this project's name must
include, at minimum:

| Requirement | Rationale |
|---|---|
| Reproducible source code for the benchmark | A number without a way to reproduce it is not evidence |
| Hardware and OS description | Performance numbers are not portable across environments without this context |
| Rust toolchain version and build profile (`--release` flags) | Compiler optimization settings materially affect results |
| Statistical methodology (repeated runs, variance reporting) | A single wall-clock measurement is not a reliable performance claim |
| Explicit statement of what is and is not being compared | E.g., "phi-pi addressing vs. naive addressing, both within this VM" is a valid, scoped comparison; "Eye of Horus vs. Python" without qualifying what workload and what aspect is being compared is not |

This mirrors the reproducibility discipline stated in the project
whitepaper's §9 ("Reproducibility"), applied specifically to future
performance claims.

## 8. Best Practices

- **Do not cite this project's performance anywhere as "fast" or "slow"
  relative to anything else** — no such comparative claim currently has
  evidentiary support, per §1 and §6.
- **When you do have a performance concern about specific code**, prefer
  filing it as an issue with a concrete reproduction and, if possible, a
  `criterion`-style microbenchmark, over informal discussion — this keeps
  the eventual full benchmarking effort (§3) grounded in real, specific
  data points rather than starting from scratch.
- **Treat the release-profile settings already configured in the
  workspace `Cargo.toml`** (`lto = true`, `codegen-units = 1`,
  `strip = "symbols"` — see [Project Architecture](Project-Architecture) §7)
  **as a starting configuration, not a validated optimum** — these are
  standard, reasonable defaults for a Rust binary distribution, not the
  result of any profiling exercise specific to this project.

## 9. Implementation Notes

- No `criterion` or other benchmarking-harness dependency is currently
  present in the workspace `Cargo.toml` — adding one is a prerequisite for
  any of the future work described in §10.
- `VmConfig::max_ticks` (default 1,000,000 — see
  [Spatial Execution Model](Spatial-Execution-Model) §9) functions as a
  safety valve against runaway execution, not a performance-tuning
  parameter; it should not be conflated with any notion of expected
  execution time for well-behaved programs.

## 10. Future Improvements

- Add a `criterion`-based benchmarking harness to the workspace once the
  stabilization criteria in §3 are met.
- Run the locality benchmark described in §6, and publish the result —
  in either direction — updating the whitepaper's and this page's
  language accordingly rather than leaving the hypothesis open
  indefinitely once data exists.
- Establish continuous-benchmarking CI (tracking performance regressions
  across commits) once a baseline benchmark suite exists — explicitly
  sequenced *after*, not before, the one-time benchmarks above.
- Investigate spatial-indexing acceleration structures for
  `nearest_vertex`/`vertices_within_radius` (§5) if and when a concrete
  program demonstrates the linear scan is a genuine bottleneck at
  realistic scale.

---

## Footer

**Eye of Horus Wiki** · Page 17 of 20 · *Performance*
Maintained alongside the reference implementation at
[github.com/Ciprian-LocalPulse/Eye-of-Horus](https://github.com/Ciprian-LocalPulse/Eye-of-Horus).
Licensed under Apache-2.0.

**Previous:** [← Design Principles](Design-Principles) · **Next:** [Contributing →](Contributing)
