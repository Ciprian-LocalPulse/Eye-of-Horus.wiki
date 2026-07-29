# Contributing


## 1. Purpose of this page

This page is the wiki-native, expanded companion to the repository's
`CONTRIBUTING.md` — covering the same ground with more worked detail and
cross-links into the specific subsystem pages a contributor is likely to
need. If you only read one thing before your first pull request, read
`CONTRIBUTING.md` for the concise version; read this page for the fuller
picture, including realistic worked examples of the two contribution
paths (direct PR vs. RFC).

## 2. Before you start: environment setup

Follow [Getting Started](Getting-Started) §2–3 to build and test the
workspace locally. Confirm `cargo test --workspace` passes cleanly before
making any changes — this establishes a known-good baseline so that any
subsequent test failure is attributable to your change, not a pre-existing
issue.

## 3. Two contribution paths

```mermaid
flowchart TD
    A["I want to contribute something"] --> B{"Does it change grammar,\nbytecode schema, or\noperational semantics?"}
    B -->|No| C["Direct PR path\n(bug fix, new stdlib function,\nadditional test, doc improvement)"]
    B -->|Yes| D["RFC path\n(new keyword, new instruction,\nsemantic change)"]

    C --> E["Open PR directly\nwith tests"]
    D --> F["Copy rfcs/0000-template.md\nto rfcs/NNNN-title.md"]
    F --> G["Open PR with\njust the RFC file"]
    G --> H["Discussion + revision"]
    H --> I{"Accepted?"}
    I -->|Yes| J["Implementation PR,\nreferencing the RFC"]
    I -->|No| K["RFC marked Rejected,\nrationale recorded"]
```

The dividing line in the decision diamond is deliberately the same
criterion stated in the root `CONTRIBUTING.md`: **grammar, bytecode
schema, and operational semantics changes require an RFC; everything else
can go straight to a pull request.**

## 4. The direct PR path, worked example

Suppose you want to add a `hypotenuse` function to
[Standard Library](Standard-Library)'s `geometry` module. This does not
touch grammar, bytecode, or semantics — it is a pure addition to a Rust
utility crate. The direct path:

1. Add the function to `eoh-stdlib/src/geometry.rs`, with a `///` doc
   comment (mandatory — see [Design Principles](Design-Principles) §3's
   sibling constraint, `#![deny(missing_docs)]`, enforced on every public
   item across the workspace).
2. Add at least one unit test in the same file's `#[cfg(test)] mod tests`
   block, following the existing style (see
   [Standard Library](Standard-Library) §4's table for the pattern other
   geometry functions follow).
3. Run `cargo test -p eoh-stdlib` to confirm the new test passes and
   nothing else regressed.
4. Open a PR describing what the function does and why it's useful,
   referencing [Standard Library](Standard-Library) if the change affects
   that page's documented function table (it does, in this example — the
   PR should update that table too, per §6 below).

## 5. The RFC path, worked example

Suppose you want to add directional pulse emission
(`PULSE_HIGGS origin, v=velocity, dir=(dx,dy,dz)`), the extension flagged
as a documented-but-unscheduled research direction in
[Pulse Engine](Pulse-Engine) §6. This changes the grammar (new optional
argument), the AST (`PulseDecl` needs a new field), the bytecode schema
(`EmitPulse` needs a direction field), and the operational semantics (the
activation predicate needs to account for directionality). This is
squarely an RFC-path change:

1. Copy `rfcs/0000-template.md` to, e.g.,
   `rfcs/0002-directional-pulses.md`.
2. Fill in **Motivation** (why isotropic-only pulses are limiting for some
   use case), **Detailed design** (the grammar diff, the AST/bytecode
   schema diff, and — critically — the small-step semantics diff, written
   in the same notation style as
   [Spatial Execution Model](Spatial-Execution-Model) §4), **Drawbacks**
   (e.g., added complexity to the activation predicate, potential
   confusion with the existing monotonicity property from
   [Pulse Engine](Pulse-Engine) §5), and **Alternatives considered** (e.g.,
   a separate `PULSE_CONE` construct instead of extending `PULSE_HIGGS`).
3. Open a PR with just the RFC file — no implementation yet.
4. Once discussion converges and the RFC is accepted, open a follow-up
   implementation PR that updates: the grammar in
   `spec/LANGUAGE_SPEC.md`, the AST in `eoh-ast`, the parser in
   `eoh-parser`, the bytecode schema in `eoh-compiler::bytecode`
   (bumping `BytecodeImage::CURRENT_VERSION` per
   [Intermediate Representation](Intermediate-Representation) §6), the VM
   dispatch in `eoh-vm`, the formal semantics in `spec/SEMANTICS.md`, and
   this wiki's [Pulse Engine](Pulse-Engine) page — all in one coherent
   change, referencing the accepted RFC.

## 6. Documentation obligations that travel with code changes

| If your PR changes... | ...you must also update |
|---|---|
| Grammar (new keyword, new syntax form) | `spec/LANGUAGE_SPEC.md`, [Parser Design](Parser-Design), [Abstract Spatial Syntax Tree](Abstract-Spatial-Syntax-Tree) |
| Bytecode instruction set | `spec/LANGUAGE_SPEC.md` §6, [Intermediate Representation](Intermediate-Representation), `BytecodeImage::CURRENT_VERSION` |
| Operational semantics (VM dispatch behavior) | `spec/SEMANTICS.md`, [Spatial Execution Model](Spatial-Execution-Model) |
| Standard library function surface | [Standard Library](Standard-Library) |
| Implementation-status of any feature | The status table in [Home](Home) §4, and `eoh status`'s output in `eoh-cli/src/main.rs` |

This table operationalizes [Design Principles](Design-Principles) §7's
principle that specification and implementation move together — a PR that
changes behavior described in one of the left-column categories without
the corresponding right-column update should be treated as incomplete in
review, not merged with a "docs follow-up later" deferral.

## 7. Code review expectations

Reviewers on this project are expected to check, in addition to ordinary
correctness review:

- **Status-word discipline** ([Design Principles](Design-Principles) §2):
  does new documentation use one of the four sanctioned status words, and
  use it accurately?
- **No `unsafe`, no missing docs**: these are compiler-enforced
  (`#![deny(...)]`), so review does not need to manually check for them,
  but a reviewer should understand *why* a build failure of this kind is
  not negotiable via `#[allow(...)]` — see
  [Design Principles](Design-Principles) §3.
- **Test coverage for new behavior**, in the module-local
  `#[cfg(test)]` style consistently used throughout this codebase (see
  any of [Coordinate System](Coordinate-System), [Pulse Engine](Pulse-Engine),
  or [Memory Model](Memory-Model)'s underlying source for the established
  pattern).
- **Honest labeling of partial work**: a PR that implements part of a
  feature should say so explicitly in its description and in any
  documentation it touches, rather than presenting partial work as
  complete.

## 8. Best Practices

- **Read the specific wiki page for the subsystem you're touching before
  writing code**, not just this page — e.g., before modifying the
  optimizer, read [Compiler Architecture](Compiler-Architecture) §6 in
  full, including its explicitly stated current limitations, so you don't
  duplicate already-understood constraints as if they were newly
  discovered bugs.
- **Keep PRs scoped to one logical change**, per the root
  `CONTRIBUTING.md`'s commit-convention guidance — a PR that both fixes a
  bug and adds an unrelated feature is harder to review and harder to
  revert cleanly if something goes wrong.
- **When in doubt about direct-PR vs. RFC path (§3), err toward RFC** —
  a small, focused RFC that turns out to have been unnecessary costs a
  short discussion thread; an unreviewed semantic change that turns out to
  need reverting costs considerably more.

## 9. Implementation Notes

- CI (`​.github/workflows/ci.yml`, described in
  [Repository Structure](Repository-Structure) §9) currently runs
  `cargo fmt --check` and `cargo clippy` with `continue-on-error: true` —
  meaning formatting and lint issues are surfaced but do not currently
  block merges. This is a deliberate, temporary leniency during the
  project's early, fast-moving stage; tightening these to blocking checks
  is listed as a Future Improvement.
- The example-program verification step in CI (running `eoh check`
  against every file in `examples/`) **does** block merges — this
  asymmetry (blocking for example-program correctness, non-blocking for
  style) reflects the project's priority ordering: correctness of
  documented, user-facing example behavior matters more, at this stage,
  than uniform code style.

## 10. Future Improvements

- Tighten `cargo fmt`/`cargo clippy` CI checks from advisory to blocking,
  once the codebase's style has had time to converge under the current
  advisory regime (§9).
- Add a CI check enforcing §6's documentation-obligation table
  automatically where feasible (e.g., flagging a PR that modifies
  `eoh-compiler::bytecode.rs` without a corresponding diff in
  `spec/LANGUAGE_SPEC.md`) — currently a manual review responsibility.
- Expand the RFC template (`rfcs/0000-template.md`) with an explicit
  checklist mirroring §6's table, making the documentation obligations of
  an eventual implementation PR clear from the RFC stage itself.

---

## Footer

**Eye of Horus Wiki** · Page 18 of 20 · *Contributing*
Maintained alongside the reference implementation at
[github.com/Ciprian-LocalPulse/Eye-of-Horus](https://github.com/Ciprian-LocalPulse/Eye-of-Horus).
Licensed under Apache-2.0.

**Previous:** [← Performance](Performance) · **Next:** [FAQ →](FAQ)
