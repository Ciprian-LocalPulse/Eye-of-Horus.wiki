# FAQ



## 1. Purpose of this page

This page collects the questions newcomers, reviewers, and skeptical
readers most commonly ask, with direct, honest answers and links to the
pages containing full detail. Where a question touches an open research
question, the answer says so explicitly rather than defaulting to a
reassuring but unsupported claim.

## 2. "Is Eye of Horus Turing-complete?"

**Honest answer: this is currently an open question, not yet well-posed.**
The grammar includes conditional branching (`IF`/`ELSE`) and iteration
(`LOOP`/`BREAK`/`CONTINUE`), and these parse into valid AST nodes — but
neither is currently lowered into executable bytecode (see
[Type System](Type-System) §6 for the full technical account). Until that
lowering exists, the *executable* subset of the language is closer to a
straight-line arithmetic-and-declaration DSL than to a general-purpose
language, and asking whether it is Turing-complete does not yet have a
well-defined subject to evaluate. Once control flow is wired into
execution (Roadmap Phase 1), this becomes a genuine open research question
the project intends to investigate and report on honestly — in either
direction.

## 3. "Is the phi-pi addressing scheme a form of encryption or hashing security?"

**No.** This question comes up because the scheme involves the golden
ratio, a constant with (undeserved, in this context) mystique attached to
it in some corners of the internet. To be maximally direct: the phi-pi
address function is a **public, deterministic, easily invertible spatial
quantization formula** (see [Coordinate System](Coordinate-System) §4 for
the exact formula). It provides no confidentiality, no security-relevant
collision resistance, and no relationship to cryptographic hash functions.
It exists purely to organize the virtual machine's internal storage, the
same role a hash function plays for any ordinary `HashMap` — nothing more.
See [Memory Model](Memory-Model) §1 and
[Coordinate System](Coordinate-System) §3 for the full, repeated statement
of this non-claim.

## 4. "Does 'Higgs pulse' mean this language simulates particle physics?"

**No.** "Higgs pulse" is a naming metaphor — the Higgs field's role in the
Standard Model (a field that activates mass in other particles on
interaction) is an apt, memorable image for "a field that triggers
activation in other things on contact," which is exactly what the
language's pulse mechanism does computationally. The implementation is
ordinary Rust code implementing a geometric distance/radius comparison
(see [Pulse Engine](Pulse-Engine) §2–3) — there is no physics simulation,
no relation to quantum field theory, and no claim of physical
correspondence. See [Pulse Engine](Pulse-Engine) §1 for the fuller
statement.

## 5. "Is this related to the historical/religious Eye of Horus symbol?"

**No**, beyond using it as an evocative project name and visual motif. The
project makes no claim of continuity with, authority over, or special
insight into Egyptological, religious, or esoteric traditions associated
with the historical symbol. Readers interested in that history should
consult Egyptological scholarship; this project's use of the name is
unrelated to that literature except by borrowed name and imagery. See
`README.md`'s framing statement in the main repository for the canonical
phrasing of this non-claim.

## 6. "Is this ready for production use?"

**No — this is explicitly a pre-alpha research implementation.** See the
implementation-status table in [Home](Home) §4 for a live, itemized
breakdown of what is implemented, partial, and planned. The project's own
`README.md` states this directly in its "Honest scope and limitations"
section, and this wiki inherits that same discipline throughout (see
[Design Principles](Design-Principles) §2). If you are evaluating this
project for a use case with production requirements, the honest answer
today is: not yet, and the roadmap (`ROADMAP.md`) is the best source for
when specific gaps might close.

## 7. "Why does the type checker not catch [some obviously wrong program]?"

Most likely because the current type checker performs **structural**
validation only (vertex counts, pulse-origin existence), not full
expression-level type checking — see [Type System](Type-System) §2 for the
precise, current boundary of what is checked. This is a known, stated
scope limitation, not a bug in the conventional sense — though if you find
a case where even the *currently intended* structural checks fail to
catch a violation they are supposed to catch, that is a genuine bug worth
reporting.

## 8. "Why does `LET x = 5.0; LET y = 10.0` behave unexpectedly?"

This is very likely the unbound-name fallback issue documented explicitly
in [Memory Model](Memory-Model) §5 and
[Spatial Execution Model](Spatial-Execution-Model) §7: because neither `x`
nor `y` is associated with an explicitly declared vertex, both currently
resolve to the same origin-address storage cell, meaning they can
silently alias each other. This is a known, prioritized issue (Roadmap
Phase 1: "strict unbound-name faulting"), not intended behavior.

## 9. "Can I call standard library functions like `centroid()` from a `.eoh` program?"

**Not yet.** `eoh-stdlib`'s functions are fully implemented and tested at
the Rust level, but are not currently wired into the language's `Call`
instruction dispatch — see [Standard Library](Standard-Library) §2 for the
precise current boundary and what "wiring them in" would entail.

## 10. "What does 'geometry-native' actually mean, concretely?"

It means every value that participates in spatial computation is stored
at an address derived from an actual point in 3-D space (via the phi-pi
lattice — [Coordinate System](Coordinate-System)), and program execution
is driven by a spatial propagation mechanism (Higgs pulses —
[Pulse Engine](Pulse-Engine)) rather than solely by a linear program
counter. See [Language Concepts](Language-Concepts) §2 for the fullest
non-formal explanation, and
[Spatial Execution Model](Spatial-Execution-Model) for the formal
operational semantics.

## 11. "Why Rust, specifically?"

Rust's compile-time memory-safety guarantees make the project's
`#![deny(unsafe_code)]` discipline ([Design Principles](Design-Principles) §3)
straightforward to enforce and verify — memory-safety bugs are ruled out
by construction across the entire workspace, which matters for a project
whose central claims are about a novel execution model's *correctness*
properties (like the monotonicity proof in
[Spatial Execution Model](Spatial-Execution-Model) §3.1) — those claims
would be considerably less trustworthy if the implementation itself could
harbor memory-safety bugs. Rust's `serde` ecosystem also made the
"every AST/MIR/bytecode node is serializable" design goal
([Abstract Spatial Syntax Tree](Abstract-Spatial-Syntax-Tree) §2) simple to
achieve uniformly.

## 12. "How can I help?"

See [Contributing](Contributing) for the full guide. In short: bug fixes,
new tests, and standard-library additions can go straight to a pull
request; grammar, bytecode-schema, or semantics changes should start as an
RFC (`rfcs/0000-template.md`). Documentation corrections — including to
this wiki — are always welcome and follow the same review process as code.

## 13. "Where do I report a security issue?"

Via GitHub's private vulnerability reporting feature on the repository,
per `SECURITY.md` — not as a public issue. See
[Repository Structure](Repository-Structure) §9 for where this policy is
configured (`.github/ISSUE_TEMPLATE/config.yml` routes reporters there
automatically).

## 14. Implementation Notes

This FAQ is maintained as a living document: as questions recur in issues,
discussions, or pull-request review, they are candidates for addition
here, keeping the answer close to the authoritative technical pages it
links to rather than re-explaining technical detail inline.

## 15. Future Improvements

- Once control flow lands and the Turing-completeness investigation (§2)
  produces a result, update this entry with the actual finding rather than
  the current "open question" framing.
- Consider linking this FAQ directly from the repository's issue templates
  as a first-response resource for common questions, reducing duplicate
  issue traffic for already-answered questions.

---

## Footer

**Eye of Horus Wiki** · Page 19 of 20 · *FAQ*
Maintained alongside the reference implementation at
[github.com/Ciprian-LocalPulse/Eye-of-Horus](https://github.com/Ciprian-LocalPulse/Eye-of-Horus).
Licensed under Apache-2.0.

**Previous:** [← Contributing](Contributing) · **Next:** [Glossary →](Glossary)
