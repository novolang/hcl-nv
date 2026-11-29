# Changelog

All notable changes to hcl-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.1 — 2026-11-29

### Changed

- Internal: the byte classes of the parser call `ascii.is_digit`, `ascii.is_hex_digit`, `ascii.is_ident_start`, `ascii.is_ident` and `ascii.hex_value` in place of the private `is_digit`, `is_hex`, `hex_value` and `is_name_start` of `hclparse`, `hclexpr` and `hclvalue`. No public signature and no answer changed.

This release requires novo 0.26.3 or later.

## 0.1.0 — 2026-11-03

### Changed

- Internal: ladders rewritten as `match` with character literals. No public signature changed.

### Fixed

- `hclparse` refuses expressions and blocks nested more than 128 deep with `HclTooDeep`.

This release requires novo 0.23.0 or later.

## [0.1.0] — 2026-10-13

**The bodies.** The interface release named every signature and left it
at `todo()`; this one fills them. The native syntax reads to a body, the
JSON syntax reads to the same body and writes it back, the writer
produces its one canonical layout, and the reference scanner answers
what a caller building a dependency graph asks it. The seven expression
forms this package holds are held; the four it refuses are refused by
name at the line and column where they appear, and `is_unsupported` is
the question that separates them from a file that is simply wrong.

Two suites are green and leak-free: `tests/hcl_tests.nv`, 34 tests —
the oracle the interface shipped — and `tests/hcl_edge_tests.nv`, 82,
added here for the cases the first leaves: every fault variant answered
by code and message, all fourteen operators refused by name, both
heredoc forms, every way HCL writes a comment, the JSON shapes that are
neither a block nor an attribute, and a formatter measured for
idempotence rather than for one pass. The 50 doc examples compile and
pass, and the API page compiles 51.

### Added

- `hclparse` — the native syntax, read to a body: attributes and blocks
  in one list in source order, comments travelling with the item below
  them, quoted strings and both heredoc forms, tuple, object, index,
  conditional and template expressions, and `parse_partial`, which reads
  what it can and reports what it dropped so a caller that only
  summarises a configuration is not stopped by one attribute it cannot
  read. `unsupported` reports every construct outside the subset in one
  pass, for the caller deciding which files it can work with.
- `hcljson` — the JSON syntax in both directions, with the schema as an
  argument rather than a guess, because `{"a": {}}` is either an
  attribute holding an object or a block of type `a` and only the
  caller knows which. `terraform_schema` is Terraform's twelve block
  types; `flat_schema` is the plain-data reading; `label_depth` is the
  label count a document's own nesting writes.
- `hclwrite` — one canonical layout out of a body, and `format`, which
  is read and write in one call. `is_canonical` is what a `--check`
  asks, and `quote` is the `${` escape rule exposed, since a caller
  building a string by hand has no other way to say it.
- `hclbody` — the document as a value: items in order, `attributes` and
  `blocks` as filters over them, `blocks_labelled`, `attr_value`, and
  `duplicate_attrs`, which is HCL's own evaluation rule kept as a
  lookup because reading the file is not the place to refuse it.
- `hclexpr` — the seven forms and the refusals, plus the reference
  scanner: `references` over an expression, `template_references` over a
  template's source text, and `ref_source`, which rebuilds the text a
  reference was read from.
- `hclvalue` — the five literal kinds, a number held as the digits the
  file wrote, `as_int`/`as_float`/`as_str` as the conversions that can
  fail, and `count_of`, which finds the duplicate keys HCL's own
  evaluation refuses.
- `tests/hcl_edge_tests.nv` — 82 tests for the edges the oracle leaves,
  including the round trip taken twice: a file with every expression
  kind in it through `format` twice, requiring the second pass to change
  nothing.

### Changed

- **Thirty `redundant-bool` sites rewritten**, `x == false` →
  `not (x)`, across both suites: eleven in the shipped
  `tests/hcl_tests.nv` and nineteen in `tests/hcl_edge_tests.nv`.  This
  is BRIEF §7's sanctioned rewrite — the linter's own suggestion, which
  cannot change a predicate.  The eleven in the shipped file were
  confirmed pre-existing first (`git show HEAD:tests/hcl_tests.nv`
  counts 11, and the tree counted the same 11 before the rewrite); the
  nineteen in the edge suite are this release's own file.  Both suites
  are green afterwards (34/0 and 82/0) and `novo.lint` reports zero on
  both.  The landing lane had left these in place to match the shipped
  file's style; the rule sanctions the edit, so the style now matches
  the linter instead.

### Fixed

- **A trailing `/* … */` after an item is dropped, as rule 16 says.**
  The parser accepted `#` and `//` after an item and faulted on the
  third comment form; the README promises all three are dropped, so
  the block-comment form is now stepped over the same way.
- **A line of nothing but spaces is not a heredoc's indent measure.**
  `common_indent` took the least indented line including blank ones,
  and a whitespace-only line measured zero — which turned an indented
  heredoc with such a line in it into one that stripped nothing at all.
  Rule 18 and the function's own comment both say the least indented
  line that has anything on it, and that is what it measures now.

### Known

- **Workaround — `json.to_int` is not used to read a JSON number's
  digits.** On the compiled leg it truncates a double toward zero where
  the interpreter answers none: `json.to_int(json.parse("1.5"))` answers
  `1` compiled and `none` interpreted, measured on 0.20.2. `hclvalue`
  and `hcljson` therefore render a JSON number with the writer
  (`json.stringify`) and take its text, so a member written `1.5` cannot
  come back as `1`. Filed as
  novo/json-get-int-and-to-int-truncate-a-double-where-the-interpreter-answers-none
  — closed with `fixed_in: 0.20.3`, which is not the installed
  toolchain; revert this when 0.20.3 is what `novo` is.
- **Workaround — `hclexpr.ref_expr_from_text` has one exit.** A refusal
  that returns while a heap local is live, where the successful path
  moves that same local into the answer, leaks one object per refusal on
  the compiled leg; the scanner refuses most of what it sees, so it
  records the fault in locals and answers once at the end, and the
  refusal names the same text it named before. Filed as
  novo/a-heap-local-moved-out-on-the-fall-through-is-not-dropped-on-an-early-return,
  still open on 0.20.2 — the filing carries the measured boundary table
  and the option-answer rows this package measured.
- **An array of objects one level under a block type reads as an
  attribute, not as repeated blocks.** Rule 13's repetition covers an
  array directly under the block type — `{"variable": [ … ]}` is two
  `variable` blocks — but Terraform's multi-instance shape puts the
  array at a label level, and `{"resource": {"aws_instance": [ … ]}}`
  reads as a block of type `resource` with no labels whose body holds
  one attribute, `aws_instance`, carrying the array.
- **A member named twice in a JSON document is one member.** JSON's own
  reader resolves the duplicate before this package sees the document,
  so `{"a": 1, "a": 2}` reads as `a = 2` and the duplicate-attribute
  rule that the native syntax enforces has nothing to fire on.
- **An unterminated `/*` is accepted**: the rest of the file is its
  comment text, and `hclparse.is_valid` says yes. Likewise an
  unterminated `${` inside a quoted string — a template is held as its
  source text, so a template whose interpolation is never closed is
  stored as written instead of faulted.
- **A quote inside an interpolation is refused.** A template written
  `"${local.m["k"]}"` stops at the inner quote and faults with
  `` `k` cannot start anything here `` — the scanner ends a quoted
  string at the first unescaped quote, so a nested quoted index key
  cannot come through the parser. A caller that needs one builds
  `HclTemplate` itself, which is the path the suite uses.
- **The reference scanner counts a directive's words.** In
  `%{ if var.x }hi%{ endif }` it reports three references — `if` and
  `endif` as well as `var.x` — because it reads names out of the
  template's text rather than parsing the directive grammar.
- **A computed index key is text, not a reference.** In
  `${local.m[var.k]}` the scanner reports the whole `local.m[var.k]`
  as one reference text, and `hclexpr.references` collects nothing from
  it: a key that is itself an expression is held as written.
- **`to_source` writes a non-literal object key bare.** An object entry
  whose key is not a literal renders as `{ var.k = 1 }`, which is not
  HCL — the writer emits what it holds rather than refusing a key that
  came from a caller-built expression.
- **No `tests/embedded_probe.nv`, and no generated `specsuite` run.**
  The absence of the probe is a claim not made rather than a claim
  skipped: a body is a tree of owned strings and the JSON syntax speaks
  `std.json`, which refuses the embedded tier. The suite carries cases
  reduced from the specification's examples and from HCL's own
  conformance suite; the cases whose expected value comes from
  evaluating a function call stay out, because this package refuses
  every function call by design.

## 0.0.2 — 2026-10-25

A file that names a sibling module's type, function or constant now has the `use` line for that module (E2033, E2003).  No signature and no behaviour changed.

## [0.0.1]

**The interface, published before anyone implements it.** Every public
type and function carries its full signature, its effect row and its
doc comment; every body is `todo()`; the release is recorded
`implemented = false`.

### Added

- `hclexpr` — the load-bearing interface, and it is a LINE rather than a
  type. HCL's expression language has eleven forms. Seven of them have
  a meaning that can be written down: literals, tuples, objects,
  references, indexes, conditionals and templates. Four do not —
  operators, function calls, `for` expressions and splats — because
  every one of them needs values, a function table or a collection's
  length, all of which are evaluation. This package holds the seven and
  REFUSES the four by name, at the position they appear. Representing
  them and declining to evaluate them was the alternative, and it is
  worse: a tool that could hold `max(var.a, var.b)` and never answer
  anything about it would let a caller build a pipeline that works
  until somebody writes a function call.
- `hclerror.is_unsupported` — the consequence, and the function a
  caller's message depends on. A syntax error means the file is wrong
  and somebody must fix it; an unsupported construct means the file is
  right and this tool is not the one to read it. Confusing the two
  sends somebody looking for a typo that is not there.
- `hclvalue` — a number is its SOURCE TEXT. Configuration files carry
  both kinds of number a binary double gets wrong: `0.1`, which has no
  exact binary form, and a nineteen-digit account identifier, which
  does not fit a mantissa. `as_int` and `as_float` are the two
  conversions, each of which can fail, and the by-product is that a
  file written back has the same numbers in it character for
  character.
- `hclbody` — attributes and blocks are ONE list in source order,
  because a writer that emitted all the attributes and then all the
  blocks would rewrite every file it touched. Comments travel with the
  item below them, which is the part of a configuration file a reviewer
  reads.
- `hcljson` — the JSON syntax needs a SCHEMA, and it is an argument
  rather than a guess. `{"a": {}}` is either an attribute holding an
  empty object or a block of type `a`, and the specification resolves
  it by saying the decision belongs to whoever knows the schema. A
  caller passes its own, and `terraform_schema` is Terraform's twelve
  block types offered so nobody retypes them.
- `hclwrite` — one canonical layout, and a round trip that is not byte
  for byte. What survives is item order, comments, the exact digits of
  every number, label quoting and template-ness; what does not is blank
  lines, alignment, trailing comments and the choice between `#` and
  `//`. `format` refuses rather than drops what it cannot hold, because
  the worst thing a formatter can do is delete something from
  somebody's file.

### Known

- `novo test` is red, and that is the release's expected state: every
  assertion in the API suite reaches `not implemented:
  hcl-nv.<module>.<fn>`.
- **HCL's `specsuite` is named but not generated.** The suite carries
  cases reduced from it and from the specification's own examples; the
  generated run lands with the implementation, minus the cases whose
  expected value comes from evaluating a function call.
- **A conditional's condition can only be a reference or a literal**,
  because operators are outside the subset. A file whose conditional
  tests `var.x == "y"` is refused at the `==`. Widening the subset to
  the comparison operators is the first thing to reconsider if this
  proves too narrow in use.
- **No `tests/embedded_probe.nv`.** The absence is a claim not made
  rather than a claim skipped: a body is a tree of owned strings, and
  the JSON syntax speaks `std.json`, which refuses the embedded tier
  outright.
