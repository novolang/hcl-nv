# Changelog

All notable changes to hcl-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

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
