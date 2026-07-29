# Design Principles



## 1. Purpose of this page

This page states the concrete engineering principles that govern day-to-day
decisions in this codebase — the operational counterpart to `VISION.md`'s
research framing and `MANIFESTO.md`'s values. Where those documents explain
*why* the project exists and what it cares about, this page explains *how*
that translates into specific, checkable engineering discipline. Every
principle below is stated with its enforcement mechanism, not left as
aspiration.

## 2. Principle: documentation status is never ambiguous

Every description of a feature, anywhere in this repository — this wiki,
`spec/`, the whitepaper, code comments — uses one of exactly four status
words, and only these four:

| Status word | Meaning | Enforcement |
|---|---|---|
| **Implemented** | Covered by passing automated tests in the reference implementation | Verifiable via `cargo test --workspace` and locating the relevant test |
| **Partial** | Some but not all of the described behavior is implemented and tested | The description explicitly states what subset works |
| **Planned** | Designed (possibly in an RFC) but not yet implemented | No corresponding code exists yet; roadmap phase cited where applicable |
| **Open question** | Genuinely undetermined — the project does not know the answer yet | Explicitly not claimed either way (e.g., Turing-completeness — see [Type System](Type-System) §6) |

This is why every wiki page in this document set includes an
"Implementation Notes" section distinct from "Future Improvements" —
the former describes *how the implemented behavior actually works
internally*, the latter describes *what does not exist yet*. Conflating
these two categories is treated as a documentation defect warranting a
correction, not a stylistic nitpick.

## 3. Principle: no `unsafe` code, anywhere, without exception

Every crate in the workspace declares `#![deny(unsafe_code)]` at the crate
root (see [Project Architecture](Project-Architecture) §2.3). This is not
a preference expressed in a style guide — it is a compiler-enforced hard
constraint. If a genuinely compelling case for `unsafe` ever arises (for
instance, a performance-critical inner loop identified through the
benchmarking process in [Performance](Performance)), the path to
introducing it runs through an RFC (see [Contributing](Contributing) §4),
not a direct pull request — the bar for lifting this constraint anywhere
in the codebase is deliberately high.

## 4. Principle: minimal core before speculative extension

The project's near-term engineering objective (stated in full in
`VISION.md` §3) is to keep the smallest possible executable core fully
specified, implemented, and tested before adding surface area. This
governs several concrete, observable decisions throughout the codebase:

- **The type checker performs structural checks only** ([Type System](Type-System) §2)
  rather than attempting full inference before the structural core is
  solid.
- **MIR and bytecode share a single representation** ([Intermediate Representation](Intermediate-Representation) §2)
  rather than introducing a distinct graph-based IR before an optimization
  pass actually needs one.
- **Standard library functions are implemented at the Rust level before
  being wired into the language** ([Standard Library](Standard-Library) §2)
  — correctness and API shape can be validated independently of the
  (larger, riskier) work of designing a built-in-function calling
  convention.
- **Directional pulses are fully implemented as a data type
  (`PulseVector`) but not yet exercised by pulse emission**
  ([Pulse Engine](Pulse-Engine) §6) — the underlying math is validated in
  isolation before being load-bearing in the execution model.

The common thread: **build and test the foundation in isolation, defer
integration until the foundation is trustworthy.** This is a direct
instance of the "independent testability" architectural goal in
[Project Architecture](Project-Architecture) §2.1, applied as a general
engineering discipline rather than only a crate-boundary concern.

## 5. Principle: no premature abstraction or extensibility

Related to but distinct from §4: the project resists adding
generalization mechanisms (plugin systems, configurable backends,
extensible type hierarchies) before a second concrete use case
demonstrates the generalization is actually needed. [Project Architecture](Project-Architecture) §5
documents a specific instance of this reasoning (declining a
separate bytecode-format crate until a second bytecode consumer exists),
and [Project Architecture](Project-Architecture) §8 explicitly lists "no
plugin architecture for new shape kinds" as an intentional current gap,
not an oversight.

**The test this principle applies:** when evaluating whether to generalize
something, the question is not "might this be useful someday" but "do we
have a second concrete, current use case that needs this generalization
today." Absent that second use case, the simpler, more specific
implementation is preferred, with the generalization path noted as a
Future Improvement rather than built preemptively.

## 6. Principle: errors are typed, not stringly-typed

Every error in the toolchain flows through `EohError`
(`eoh_core::error::EohError`), a `thiserror`-derived enum with a fixed set
of variants (`Geometry`, `Lex`, `Parse`, `Type`, `Runtime`, `Io`,
`NotImplemented`). This is what makes the diagnostic taxonomy in
[Compiler Architecture](Compiler-Architecture) §7 possible — a consumer
(the CLI today, the LSP eventually) can pattern-match on error *kind*, not
parse error *strings*, to determine what stage failed and how to present
it. New error conditions should extend this enum rather than introducing
`anyhow::anyhow!()` ad hoc string errors within library crates (the CLI's
own top-level error handling, by contrast, does use `anyhow` — that
boundary is deliberate: library code produces typed errors, application
code at the outermost layer is permitted looser error handling for
ergonomic reporting to the terminal).

## 7. Principle: specification and implementation move together

Grammar changes, bytecode-schema changes, and operational-semantics
changes are required (per [Contributing](Contributing) §2) to update the
corresponding `spec/` document in the same change that implements them.
This wiki's cross-referencing discipline (every technical page pointing
back to `spec/LANGUAGE_SPEC.md` or `spec/SEMANTICS.md` as the ultimate
authority — see [Repository Structure](Repository-Structure) §4) exists
specifically to make specification drift visible and correctable, rather
than allowing the specification to silently fall out of sync with what the
code actually does.

## 8. Principle: metaphor is not evidence

As stated directly on their respective pages,
[Pulse Engine](Pulse-Engine) §1 and [Memory Model](Memory-Model) §1 open
with explicit non-claims: the "Higgs pulse" name is a physics metaphor,
not a physics model; the phi-pi addressing scheme's use of the golden
ratio is an aesthetic and (unverified-but-plausible) locality choice, not
a cryptographic mechanism. This principle — that an evocative name or a
mathematically elegant constant is never, by itself, evidence of a
functional property — is treated as load-bearing enough to the project's
credibility that it is restated at the top of every page where the
metaphor in question could otherwise be over-read.

## 9. How these principles resolve disagreements

When a design discussion reaches an impasse, these principles provide a
tiebreaker, roughly in this order of appeal:

1. Does one option keep the executable core smaller and more fully tested
   (§4)? Prefer it.
2. Does one option avoid introducing generalization without a second
   concrete need (§5)? Prefer it.
3. Does one option keep specification and implementation more tightly
   coupled (§7)? Prefer it.
4. If genuinely undecided, open an RFC (see [Contributing](Contributing) §4)
   rather than resolving it through implementation-first fait accompli.

## 10. Best Practices

- **Before writing a design document or wiki page, check the four status
  words in §2** and use them consistently — inventing a fifth status word
  ("mostly done," "should work") reintroduces the ambiguity this
  discipline exists to prevent.
- **When reviewing a pull request, treat a missing "Implementation Notes
  vs. Future Improvements" distinction in accompanying documentation as a
  blocking review comment**, not a nitpick — per §2's rationale.
- **When tempted to add a configuration option, plugin hook, or extension
  point, first write down the second concrete use case that needs it**
  (§5) — if you cannot articulate one, the option should not be added yet.

## 11. Implementation Notes

- The `EohError` taxonomy (§6) is deliberately kept to seven variants as
  of this writing, rather than one variant per specific failure — this
  keeps pattern-matching consumers (CLI, future LSP) manageable, at the
  cost of the `String` payload inside each variant needing to carry
  enough detail for the message to be useful on its own.
- No automated tooling currently enforces §2's status-word discipline or
  §7's specification-implementation coupling — both are currently
  process/review disciplines, not CI-enforced checks. See
  [Repository Structure](Repository-Structure) §13 for a related Future
  Improvement (a CI check for wiki link integrity) that could be extended
  to check for stray, non-standard status language.

## 12. Future Improvements

- Consider a lightweight CI lint that flags non-standard status
  vocabulary (words other than the four in §2) in Markdown files under
  `spec/`, `whitepaper/`, and this wiki, closing the gap noted in §11.
- Formalize §9's tiebreaker ordering as part of the RFC template
  (`rfcs/0000-template.md`'s "Alternatives considered" section could
  explicitly reference these principles) to make design-discussion
  reasoning more consistent and auditable over time.

---

## Footer

**Eye of Horus Wiki** · Page 16 of 20 · *Design Principles*
Maintained alongside the reference implementation at
[github.com/Ciprian-LocalPulse/Eye-of-Horus](https://github.com/Ciprian-LocalPulse/Eye-of-Horus).
Licensed under Apache-2.0.

**Previous:** [← Repository Structure](Repository-Structure) · **Next:** [Performance →](Performance)
