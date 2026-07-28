# Parser Design


## 1. Purpose of this page

This page documents the front end of the Eye of Horus toolchain: the
`eoh-lexer` and `eoh-parser` crates. It covers the tokenization rules, the
recursive-descent grammar structure, the precedence-climbing algorithm used
for expressions, and the specific design decisions that shape how source
text becomes an AST. Readers extending the grammar (adding a new keyword or
expression form) should treat this page as the primary reference before
touching code.

## 2. Lexical analysis (`eoh-lexer`)

### 2.1 Design choice: hand-written, not generated

The lexer is a hand-written `Lexer<'src>` struct walking a `CharIndices`
iterator, rather than being generated from a regex-based specification
(e.g. via `logos` or a similar crate). This choice trades a small amount of
implementation verbosity for two benefits: zero macro-generated code to
debug when something goes wrong, and complete control over error-recovery
behavior, which matters for a language whose diagnostic quality is a
first-class design goal (see [Design Principles](Design-Principles) §1).

### 2.2 Token taxonomy

```mermaid
graph TD
    T["TokenKind"] --> KW["Keywords\nORIGIN, VERTEX, EDGE,\nSHAPE_*, PULSE_HIGGS,\nLET, FN, RETURN, IF, ELSE,\nLOOP, BREAK, CONTINUE, IMPORT"]
    T --> LIT["Literals\nFloat(f64), StringLit(String), Bool(bool)"]
    T --> ID["Ident(String)"]
    T --> PUNCT["Punctuation\n, . : ; ( ) { } [ ]\n= == != < > <= >=\n+ - * / % ->"]
    T --> STRUCT["Structural\nComment(String), Eof"]
```

Every token carries a `Span` (`eoh_core::span::Span`) recording its exact
byte range and source-file id, used uniformly across the toolchain for
diagnostic reporting — see [Abstract Spatial Syntax Tree](Abstract-Spatial-Syntax-Tree)
§2 for how spans propagate into AST nodes.

### 2.3 Negative numbers are not a lexical class

A specific, deliberate design decision: **the lexer never produces a
"negative float" token.** The character `-` always lexes as the `Minus`
punctuation token, regardless of what follows it. So `-1.0` lexes as two
tokens: `Minus`, then `Float(1.0)`.

**Rationale:** a context-sensitive lexer that decides "is this `-` a unary
negation prefix or a binary subtraction operator" based on surrounding
context conflates lexical and syntactic concerns, and is a well-known
source of subtle bugs in hand-written lexers (the lexer would need to track
"was the previous token an operand" state). By keeping `-` context-free at
the lexical level, all disambiguation is pushed to the parser, which has
the full grammatical context needed to do it correctly — see §3.3 and §4.1
below for how the parser handles this.

**Historical note:** an earlier internal version of the lexer attempted a
lookahead heuristic (checking whether the character following `-` was a
digit) to decide whether to lex a negative-number token directly. This
heuristic was buggy in practice (it mishandled certain byte-boundary cases)
and was removed in favor of the context-free design described above, which
is both simpler and strictly more correct.

### 2.4 String and comment handling

String literals support the escape sequences `\n`, `\t`, `\\`, and `\"`;
any other escape sequence is a lex error. Comments begin with `//` and
extend to end of line; there is no block-comment syntax in the current
grammar (see [Glossary](Glossary) for planned syntax reserved for future
use).

## 3. The grammar, structurally

The full EBNF grammar lives in `spec/LANGUAGE_SPEC.md` and is authoritative;
this section explains the grammar's *shape* and design rationale rather
than restating it verbatim.

### 3.1 Two-tier structure: items and expressions

The grammar has two clearly separated tiers:

```text
Module = { Item }

Item = OriginDecl | VertexDecl | EdgeDecl | ShapeDecl
     | PulseDecl | LetDecl | FnDecl | ImportDecl

Expr = comparison-precedence expression grammar
     (standard precedence climbing: cmp -> add -> mul -> unary -> primary)
```

Items are Eye-of-Horus-specific declarative forms (there is no generic
"statement" at module level — every top-level construct is one of the
eight `Item` variants). Expressions, by contrast, follow a fairly
conventional arithmetic-expression grammar, deliberately kept close to what
a reader from any C-family or Rust-like language would expect, since there
is no research value in inventing novel expression syntax for what is
fundamentally ordinary arithmetic.

### 3.2 Precedence climbing for expressions

```mermaid
graph TD
    E["parse_expr()"] --> CMP["parse_cmp()\n== != < > <= >="]
    CMP --> ADD["parse_add()\n+ -"]
    ADD --> MUL["parse_mul()\n* / %"]
    MUL --> UN["parse_unary()\nunary -"]
    UN --> PRIM["parse_primary()\nliterals, idents, calls,\nparenthesized exprs"]
```

Each level calls the level below it and then loops, consuming
same-precedence operators left-associatively — the standard technique for
recursive-descent expression parsing. This gives the grammar in §3.1's
informal notation its precise, unambiguous meaning: `a + b * c` parses as
`a + (b * c)` because `parse_mul` is called from within `parse_add`'s loop
body, not the reverse.

### 3.3 Where unary negation is resolved

Following from §2.3, the parser resolves the "is this `-` unary or binary"
question in exactly two places:

1. **`parse_unary()`** — if the next token is `Minus`, it is treated as a
   unary prefix, and `parse_primary()` is called for the operand.
2. **`parse_float_expr()`** — a specialized helper used specifically for
   coordinate components (`VERTEX name -1.0, 2.0, 3.0`), which also
   recognizes a leading `Minus` and wraps the result in `UnOp(Neg, ...)`.

Everywhere else in the grammar, `Minus` between two already-parsed operands
is unambiguously the binary subtraction operator, since `parse_add()`'s
loop only consumes `Minus` *after* successfully parsing a left-hand operand.

## 4. Item-specific parsing methods

Each `Item` variant has a dedicated parsing method, directly named after
the grammar rule it implements — this 1:1 naming convention
(`parse_origin`, `parse_vertex`, `parse_edge`, `parse_shape`, `parse_pulse`,
`parse_let`, `parse_fn`, `parse_import`) is a deliberate readability choice:
a contributor looking for "where is `PULSE_HIGGS` parsed" can find it by
name alone, without needing to trace dispatch logic.

### 4.1 A representative example: `parse_shape`

The shape-parsing method illustrates a grammar subtlety worth calling out:
shapes accept a variable-length vertex list *followed optionally* by a
named scalar parameter (`size=expr` for cubes, `r=expr` for spheres). The
parser distinguishes "another vertex name" from "the start of a named
parameter" via one token of lookahead:

```text
SHAPE_CUBE box A, size=2.0
                ^^^^^^^^^^
                after consuming "A,", the parser peeks two tokens ahead:
                is the next token an Ident immediately followed by "="?
                if yes -> stop the vertex list, parse a named parameter
                if no  -> continue consuming vertex names
```

This is implemented via `self.tokens.get(self.cursor + 1)` — a direct
two-token lookahead rather than a full backtracking parse — which keeps the
parser's overall structure single-pass and backtrack-free (see §5).

## 5. Design constraint: no backtracking

The parser is deliberately built to require **at most one token of
lookahead** at any decision point (with the single documented exception in
§4.1, which uses two tokens of lookahead for a narrowly scoped case). There
is no general backtracking, no arbitrary lookahead, and no parser
combinator library providing implicit backtracking behavior.

**Rationale:** bounded lookahead keeps parsing behavior easy to reason
about and easy to extend without introducing accidental grammar ambiguity —
a common failure mode in hand-written parsers that "just try parsing it one
way, and if that fails, try another" is that error messages become
confusing (which attempt's failure should be reported?) and worst-case
parsing time can become non-linear in pathological grammars. Eye of
Horus's grammar is specifically designed to remain LL(1)-parseable (with
the one documented LL(2) exception) as new grammar rules are added — this
is a standing design constraint for any future grammar RFC, not merely an
implementation accident.

## 6. Error recovery: current status

The current parser is **not** error-recovering: on the first parse error,
`parse_module()` returns immediately with `Err(EohError::Parse{...})`
rather than attempting to skip the malformed construct and continue
collecting further errors. This means `eoh check` on a file with multiple
syntax errors reports only the first one per invocation.

This is a known, explicitly scoped limitation. Multi-error recovery
(commonly implemented via "panic mode" — skipping tokens until a
synchronization point like a statement boundary, then resuming) is
tracked as a Roadmap item once the core grammar stabilizes; it is
deliberately deferred because implementing recovery for a still-changing
grammar means repeatedly reimplementing synchronization logic as grammar
rules shift.

## 7. Testing strategy

Parser tests live in `eoh-parser/src/parser.rs`'s `#[cfg(test)] mod tests`
block and follow a consistent pattern: lex a source string, parse it, and
assert on the shape of the resulting AST via pattern matching (e.g.
`assert!(matches!(&m.items[0], Item::Vertex(v) if v.name == "A"))`). This
style is chosen over snapshot testing (comparing against a serialized
golden AST) because pattern-matching assertions remain readable and
intention-revealing even as the AST's `serde` representation evolves —
snapshot tests would require regeneration on every AST schema change,
obscuring what property is actually being tested.

## 8. Best Practices

- **When adding a new keyword, update three places together**: the
  `TokenKind` enum and its `Display` impl (`eoh-lexer/src/token.rs`), the
  `Lexer::keyword` match table (`eoh-lexer/src/lexer.rs`), and the
  corresponding `Item` variant plus `parse_*` method
  (`eoh-ast`/`eoh-parser`). Missing any one of these produces confusing
  "unknown identifier" errors instead of a clear grammar error.
- **Keep new grammar rules LL(1) wherever possible** (§5) — if a new
  construct seems to require more than one token of lookahead, treat that
  as a signal to reconsider the surface syntax via an RFC before
  implementing a lookahead workaround.
- **Add a parser unit test for every new grammar rule** in the same style
  as §7, asserting on AST shape rather than on serialized output.

## 9. Implementation Notes

- The `Parser` struct holds `tokens: Vec<Token>` and a `cursor: usize`
  rather than an iterator, allowing simple lookahead via direct indexing
  (`self.tokens.get(self.cursor + 1)`) — this is a pragmatic trade-off of
  a small amount of extra memory (the full token vector, materialized
  up front by the lexer) for parser-implementation simplicity.
- `Parser::expect()` compares tokens via `std::mem::discriminant`, matching
  on token *kind* while ignoring payload — this means `expect(&TokenKind::Ident(String::new()))`
  correctly matches any identifier regardless of its actual string value,
  which is the intended behavior for a generic "expect an identifier here"
  check.

## 10. Future Improvements

- Multi-error recovery via panic-mode synchronization, once the core
  grammar stabilizes (§6).
- Extend the grammar to support block-scoped `LET` bindings inside `IF`/
  `LOOP` bodies once those constructs are wired into execution — see
  [Type System](Type-System) §6 and [Compiler Architecture](Compiler-Architecture) §3.
- Consider a formal grammar-conformance test suite that checks the
  `spec/LANGUAGE_SPEC.md` EBNF grammar and the parser implementation stay
  in sync automatically, rather than relying on manual review.

---

## Footer

**Eye of Horus Wiki** · Page 7 of 20 · *Parser Design*
Maintained alongside the reference implementation at
[github.com/Ciprian-LocalPulse/Eye-of-Horus](https://github.com/Ciprian-LocalPulse/Eye-of-Horus).
Licensed under Apache-2.0.

**Previous:** [← Compiler Architecture](Compiler-Architecture) · **Next:** [Abstract Spatial Syntax Tree →](Abstract-Spatial-Syntax-Tree)
