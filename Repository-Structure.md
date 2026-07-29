# Repository Structure



## 1. Purpose of this page

This page is a directory-by-directory map of the repository, intended as
the first stop for anyone orienting themselves in the codebase — "where
do I make this change" answered concretely, cross-referenced to the wiki
pages that go deeper on each area's internal design.

## 2. Top-level layout

```text
Eye-of-Horus/
├── crates/                 Rust workspace -- the reference implementation
├── spec/                   Formal grammar (EBNF) + operational semantics
├── whitepaper/              Academic research paper
├── rfcs/                    Design-decision records (RFC process)
├── book/                    Long-form tutorial ("The Eye of Horus Book")
├── examples/                Runnable .eoh programs
├── editors/vscode/          Syntax-highlighting extension
├── website/                 Documentation site scaffold
├── .github/                 Issue templates, CI workflow
├── README.md, VISION.md, MANIFESTO.md, ...   Root-level narrative docs
└── Cargo.toml               Workspace manifest
```

## 3. `crates/` — the nine-crate workspace

Full architectural treatment is in
[Project Architecture](Project-Architecture); this table is a quick-lookup
index:

| Crate | One-line purpose | Primary source files to know |
|---|---|---|
| `eoh-core` | Geometry primitives, coordinates, pulses, errors | `coordinates.rs`, `pulse.rs`, `field.rs`, `error.rs` |
| `eoh-lexer` | Tokenizer | `lexer.rs`, `token.rs` |
| `eoh-ast` | AST node definitions | `lib.rs` (single-file crate) |
| `eoh-parser` | Recursive-descent parser | `parser.rs` |
| `eoh-compiler` | Resolver, type-checker, MIR, optimizer, emitter | `resolver.rs`, `typeck.rs`, `lower.rs`, `optimise.rs`, `emit.rs`, `bytecode.rs` |
| `eoh-vm` | Spatial virtual machine | `vm.rs` |
| `eoh-stdlib` | Built-in geometry/math/spatial functions | `geometry.rs`, `math.rs`, `spatial.rs` |
| `eoh-lsp` | Language Server Protocol (scaffolded) | `server.rs`, `capabilities.rs`, `diagnostics.rs`, `handlers.rs` |
| `eoh-cli` | The `eoh` command-line tool | `main.rs` |

## 4. `spec/` — formal specification

| File | Contents |
|---|---|
| `LANGUAGE_SPEC.md` | Full EBNF grammar, static semantics summary, bytecode instruction reference |
| `SEMANTICS.md` | Small-step operational semantics, formally notated |

These are the **authoritative** technical references — this wiki's
[Spatial Execution Model](Spatial-Execution-Model) and other technical
pages are elaborations and cross-referenced explanations of the content in
`spec/`, not independent sources of truth. Where a wiki page and `spec/`
disagree, `spec/` wins, and the wiki page should be corrected.

## 5. `eoh-lsp` in detail: what "scaffolded" means precisely

Because this crate's status is easy to misjudge from the outside, it is
worth detailing exactly what exists:

```mermaid
graph TD
    LSP["eoh-lsp"] --> SRV["server.rs\nLspServer::new() -- implemented\nLspServer::run() -- todo!()"]
    LSP --> CAP["capabilities.rs\nserver_capabilities() -- implemented,\nreturns valid LSP 3.17 JSON"]
    LSP --> DIAG["diagnostics.rs\nto_lsp_diagnostic() -- implemented,\nconverts EohError to LSP diagnostic JSON"]
    LSP --> HAND["handlers.rs\ninitialize(), hover(), completion()\n-- implemented as static/stub responses"]
```

Every module in `eoh-lsp` compiles, and `capabilities`, `diagnostics`, and
the static portions of `handlers` are directly unit-testable and produce
correct LSP-shaped JSON today. What is genuinely missing is the **JSON-RPC
transport and event loop** — reading `Content-Length`-framed messages from
stdin, dispatching them to the appropriate handler, and writing responses
back to stdout. `LspServer::run()` is a `todo!()` precisely at this
integration point. This is a well-scoped, well-understood remaining task
(Roadmap Phase 3), not an open design question.

## 6. `editors/vscode/` in detail

Contains a minimal but complete TextMate-grammar-based syntax-highlighting
extension: `package.json` (extension manifest), `language-configuration.json`
(bracket matching, comment syntax), and
`syntaxes/eoh.tmLanguage.json` (the actual highlighting rules, covering
keywords, shape kinds, strings, numbers, booleans, and operators). This
extension is genuinely usable today for syntax highlighting via manual
installation (see the extension's own `README.md`), independent of the
LSP work in §5 — highlighting via TextMate grammar and language-server
features (hover, completion, diagnostics) are entirely separate mechanisms
in VS Code's extension model, so one being complete does not depend on the
other.

## 7. `examples/` — the runnable program corpus

Every `.eoh` file in this directory is verified, via CI (see §9), to pass
`eoh check` — this is a hard guarantee, not an aspiration: a broken example
program is treated as a build failure. As of this writing the corpus
includes a tetrahedron example (exercising `VERTEX`, `EDGE`, `SHAPE_TETRA`,
`PULSE_HIGGS`), a cube example (exercising `LET` and named shape
parameters), and a functions example (exercising `FN` declarations,
parsed but not yet executable per [Type System](Type-System) §6's control
flow caveat — note that this specific example does not use control flow,
only straight-line function bodies).

## 8. `book/` and `whitepaper/`

| Directory | Audience | Style |
|---|---|---|
| `book/` | Newcomers, tutorial-style learning | Narrative, example-driven, mirrors [Getting Started](Getting-Started) and [Language Concepts](Language-Concepts) but in extended long-form chapters |
| `whitepaper/` | Researchers, academic audience | Formal paper structure (abstract, related work, formal claims, open problems, reproducibility section) |

This wiki sits conceptually **between** these two: more systematic and
complete than the book's narrative chapters, more implementation-grounded
and cross-linked than the whitepaper's academic prose. All three should
stay consistent on factual claims (implementation status, formal
properties) even though they differ in style and audience.

## 9. `.github/` — automation and community process

| File | Purpose |
|---|---|
| `workflows/ci.yml` | Builds the workspace, runs the full test suite, checks formatting/lints (non-blocking initially), and runs `eoh check` against every file in `examples/` |
| `ISSUE_TEMPLATE/bug_report.md` | Structured bug-report template, requesting a minimal reproduction |
| `ISSUE_TEMPLATE/feature_request.md` | Structured feature-request template, pointing substantial design changes toward the RFC process |
| `ISSUE_TEMPLATE/config.yml` | Routes security reports away from public issues, toward private advisory reporting |

## 10. Root-level narrative documents, and how they relate to this wiki

| Document | Relationship to this wiki |
|---|---|
| `README.md` | Entry point; summarizes and links to everything, including this wiki |
| `VISION.md` | The research question and long-term aspiration — see [Home](Home) §2 for the wiki's restatement |
| `MANIFESTO.md` | Project values — informs the tone and honesty discipline followed throughout this wiki |
| `ROADMAP.md` | Phased plan — every "Future Improvements" section in this wiki cross-references relevant roadmap phases |
| `CONTRIBUTING.md` | Contributor workflow — elaborated at length in [Contributing](Contributing) |
| `rfcs/` | Individual design-decision records — referenced throughout this wiki wherever a design choice merits deeper justification (e.g. [Coordinate System](Coordinate-System) §6 references RFC 0001) |

## 11. Best Practices

- **When you can't find where a behavior lives, start from this page's
  crate table (§3), not from grepping blindly** — the crate-to-file
  mapping here is kept current and is the fastest orientation path for a
  newcomer.
- **Treat `spec/` as ground truth over any wiki page** (§4) when the two
  seem to disagree — and file a documentation-bug issue against the wiki
  page in that case.
- **Verify example-program claims (§7) by actually running `eoh check`**
  against the file in question rather than trusting a stale description —
  CI enforces this automatically, but local verification during
  development is faster feedback.

## 12. Implementation Notes

- The repository does not currently use a monorepo tool beyond Cargo's
  native workspace support (§3) — no Bazel, no Nx, no custom build
  orchestration. This is appropriate given the current single-language
  (Rust), single-toolchain scope; revisit only if a genuinely
  polyglot build requirement emerges (e.g., a non-Rust website build
  pipeline needing coordination with the Rust workspace).
- `website/` is a scaffold directory for a future documentation site,
  distinct from this wiki — its relationship to the wiki (mirror,
  supplement, or eventual replacement) has not yet been decided via RFC.

## 13. Future Improvements

- Wire the `eoh-lsp` event loop (§5), the single most-requested missing
  piece of tooling per informal roadmap prioritization.
- Package the VS Code extension (§6) for Marketplace publication, rather
  than requiring manual installation.
- Decide, via RFC, the long-term relationship between `website/` and this
  wiki — whether the website should auto-generate from wiki content, link
  to it, or serve an entirely distinct purpose (e.g., a public-facing
  landing page separate from technical reference material).
- Add a CI check that verifies every wiki cross-link (the `[Page Name](Page-Name)`
  links used throughout) resolves to an actual page file, preventing link
  rot as pages are renamed or reorganized.

---

## Footer

**Eye of Horus Wiki** · Page 15 of 20 · *Repository Structure*
Maintained alongside the reference implementation at
[github.com/Ciprian-LocalPulse/Eye-of-Horus](https://github.com/Ciprian-LocalPulse/Eye-of-Horus).
Licensed under Apache-2.0.

**Previous:** [← Standard Library](Standard-Library) · **Next:** [Design Principles →](Design-Principles)
