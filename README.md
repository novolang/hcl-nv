# hcl-nv

HCL is a configuration language. It is what Terraform, Packer, Nomad and
Vault are written in, and its second version, HCL2, is specified in the
[HCL native syntax specification](https://github.com/hashicorp/hcl/blob/main/hclsyntax/spec.md)
and the [HCL JSON syntax specification](https://github.com/hashicorp/hcl/blob/main/json/spec.md).
This package reads an HCL2 file into a typed document, and writes one
back, in novo-lang.

**Status: NOT IMPLEMENTED — interface only.** Every function is declared
with its full signature, but every body is a `todo()` that panics when
called. The package is published so its design can be reviewed and
depended on before it is implemented. Version 0.1.0 will be the first
working release.

## What HCL is

An HCL file is a **body**. A body holds two kinds of thing.

An **attribute** is a name, an `=`, and an expression:

```
region = "eu-north-1"
```

A **block** is a type, zero or more labels, and a body of its own:

```
resource "aws_instance" "web" {
  ami = "ami-1"
}
```

That is the whole structure. Everything else in a configuration file is
an expression inside an attribute.

HCL itself gives no meaning to a block type or a label. The block above
is of type `resource` with the labels `aws_instance` and `web`; that the
first label names a kind of cloud resource is Terraform's convention,
not the language's.

An **expression** is one of these.

| Form | Example |
| --- | --- |
| Literal | `null`, `true`, `1.5`, `"plain"` |
| Tuple | `[1, 2]` |
| Object | `{ a = 1 }` |
| Reference | `var.region`, `local.tags["env"]` |
| Index | `local.m[var.k]` |
| Conditional | `cond ? a : b` |
| Template | `"hello ${var.name}"` |
| Operator | `1 + 2`, `a == b` |
| Function call | `max(1, 2)` |
| `for` expression | `[for x in xs : x]` |
| Splat | `aws_instance.web[*].id` |

A **template** is a quoted string or a heredoc that contains `${…}`.
The text inside the braces is another expression, and its value is
inserted where it stands.

HCL has a **second syntax**, in JSON, which describes the same
documents. A `.tf.json` file and a `.tf` file are the same kind of
document, and every tool that reads one reads the other.

## What this package reads

The first seven expression forms in the table, and not the last four.

The first seven have a meaning that can be written down. The last four
do not: an operator needs its operands' values, a function call needs a
table of functions somebody assembled, a `for` needs a collection to
iterate, and a splat needs to know how long that collection is. All
four are **evaluation**, and this package does not evaluate.

So a file containing one of them is refused, by name, at the line and
column where it appears. `hclerror.is_unsupported` separates that
refusal from a syntax error, because the two mean opposite things to
whoever reads the message: a syntax error means the file is wrong, and
this means the file is right and this is not the tool for it.

A **template is held as its source text**, interpolation markers and
all. `hclexpr.template_references` reads the references out of that
text, which is what a caller building a dependency graph wants.

## Install

```
novo pkg add hcl-nv
```

## Example

```novo
use hclparse
use hclbody
use hclvalue
use hclerror

fn main() [io]
    let source = "resource \"aws_instance\" \"web\" {\n  ami = \"ami-1\"\n}\n"

    match hclparse.parse(source)
        Err(e) =>
            // A syntax error and an unsupported construct read the
            // same way here and mean different things to the user.
            if hclerror.is_unsupported(e)
                println("good HCL this tool does not read: ${e.message()}")
            else
                println("bad HCL: ${e.message()}")
        Ok(body) =>
            // Every aws_instance block in the file. This package knows
            // nothing about resources; the labels are just labels.
            let instances = hclbody.blocks_labelled(body, "resource", ["aws_instance"])
            println("${list.len(instances)} instance(s)")

            // The value of one attribute, when it is a literal.
            match hclbody.attr_value(hclbody.block("resource", []).body, "ami")
                Err(e) => println("ami: ${e.message()}")
                Ok(v)  =>
                    match hclvalue.as_str(v)
                        Err(e) => println(e.message())
                        Ok(s)  => println("ami is ${s}")
```

Build and test with `novo pkg build` and `novo test`. Today `novo test`
fails on purpose: every test reaches a
`not implemented: hcl-nv.<module>.<fn>` panic. The tests are the
specification the implementation will have to satisfy.

## What the package contains

| Module | Contents |
| --- | --- |
| `hclerror` | Every refusal, with the line and column it was found at, and the question of which kind it is. |
| `hclvalue` | The five kinds of value a literal expression denotes, with a number held as the digits the file wrote. |
| `hclexpr` | The seven expression forms this package holds, and the references inside them. |
| `hclbody` | The document: attributes and blocks in source order, with the lookups a configuration reader makes. |
| `hclparse` | The native syntax, read to a body. |
| `hcljson` | HCL's JSON syntax, read to the same body and written back. |
| `hclwrite` | A body back to the native syntax, in one canonical layout. |

## How to choose an entry point

**`hclparse.parse` reads a whole file and stops at the first fault.**
Use it for a tool that will rewrite the file, because a body with
anything missing would delete it on the way out.

**`hclparse.parse_partial` reads what it can.** The attributes whose
expressions are outside the subset are dropped and reported, so a tool
that summarises a configuration is not stopped by one it cannot read.
Never write back a body from this.

**`hclparse.unsupported` reports every construct outside the subset in
one pass.** Use it to decide, before starting, which files in a
directory this tool can work with.

**`hcljson.read` takes the JSON syntax** and needs a schema, because
JSON has no way to tell a block from an attribute whose value is an
object. `hcljson.terraform_schema` is Terraform's own list of block
types, and `hcljson.flat_schema` treats every member as an attribute.

**`hclwrite.format` is read and write in one call**, which is what a
formatter's `--fix` does. `hclwrite.is_canonical` is what its `--check`
asks.

## The rules a user needs

1. **A block type and a label mean nothing to HCL.** Any meaning is the
   consumer's. `hclbody.blocks_labelled` is how a caller applies its
   own.
2. **Attributes and blocks are one list in source order.**
   `hclbody.attributes` and `hclbody.blocks` filter it. A writer that
   emitted all the attributes first would rewrite every file it
   touched.
3. **Operators, function calls, `for` expressions and splats are
   refused by name.** So is a `dynamic` block, which generates blocks
   from a collection and is evaluation in a block's clothes.
   `hclerror.is_unsupported` is true for all five.
4. **A conditional's condition is a reference or a literal.** Operators
   are outside the subset, so `var.x == "y" ? a : b` is
   `HclOperatorUnsupported` at the `==`.
5. **A quoted string with no interpolation is a literal; one with
   interpolation is a template.** A template is held as its source
   text and never becomes a value. The same is true of a heredoc.
6. **A string in the JSON syntax is a template**, whatever it looks
   like. That is the specification's rule and it is why `"${var.x}"`
   works in a `.tf.json` file.
7. **Only a literal expression has a value.** `hclexpr.value_of`
   answers `HclNotLiteral` naming the kind that stopped it — and a
   tuple holding one reference is not literal, which is the case a
   shallow check gets wrong.
8. **A number is its source text.** `1.50`, `1e3` and `0.1` come back
   exactly as written. `hclvalue.as_int` and `hclvalue.as_float` are
   where a caller converts, and where precision is lost.
9. **`hclvalue.as_int` refuses a number with a fraction.** A port
   written `8080.5` is a mistake somebody should be told about.
10. **An object value keeps its order and its duplicates.**
    `hclvalue.count_of` finds the duplicate that HCL's own evaluation
    refuses.
11. **Two attributes of one name in a body is a parse error.** HCL's
    own evaluation refuses it, so reading it as last-one-wins would be
    reading a file no real tool accepts.
12. **The JSON syntax needs a schema.** `{"a": {}}` is either an
    attribute holding an empty object or a block of type `a`, and the
    specification says whoever knows the schema decides.
13. **Nesting under a block type in the JSON syntax is its labels.**
    `{"resource": {"aws_instance": {"web": {…}}}}` is two labels. An
    array of objects under a block type is a repetition of that block.
14. **The writer produces one canonical layout.** Two spaces per level,
    one space either side of `=`, a blank line between blocks, no
    column alignment, a trailing newline.
15. **A round trip is not byte for byte.** What is preserved: item
    order, the comments above each item, the exact digits of every
    number, whether each label was quoted, whether a string was a
    template. What is not: blank lines the author wrote, alignment,
    comments on the same line as an item, and the choice between `#`
    and `//`.
16. **Comments travel with the item below them.** A comment after an
    item on the same line is dropped.
17. **`hclwrite.quote` escapes `${` as `$${`.** Without it, a string
    containing those two characters would come back as an
    interpolation.
18. **The indented heredoc strips by its least indented line.** That is
    HCL's own rule, and `hclparse.strip_heredoc_indent` is it.

## What is not included

- **Evaluation.** No expression is ever given a value beyond the
  literal one it already has. A scope of variables, a table of
  functions and the `file()` family are all the caller's, and the last
  of them reads the disk.
- **Operators, function calls, `for` expressions, splats and `dynamic`
  blocks.** See rule 3. Representing them and refusing to evaluate them
  was the alternative, and it would let a caller build a pipeline that
  works until somebody writes a function call.
- **Terraform.** This reads the language Terraform is written in.
  `hcljson.terraform_schema` is a list of twelve strings, offered so
  that every consumer does not retype them, and it is not a claim to
  understand a resource.
- **Type constraints.** `type = string` in a `variable` block is an
  expression in Terraform's own type-expression language, which is not
  HCL's. It arrives here as a reference named `string`.
- **HCL1.** It is a different language with a different grammar, and a
  reader that half-understood it would be worse than one that says so.
- **Reading the file.** Opening a path costs `[fs]`. The caller reads
  the text and hands it over.

## Related packages

- [toml-nv](https://novo-lang.org/packages/toml-nv) and
  [yaml-nv](https://novo-lang.org/packages/yaml-nv) are the other two
  configuration formats a program is likely to meet. Both have values
  and no expressions, so both can be fully evaluated on reading.
- [toml-edit-nv](https://novo-lang.org/packages/toml-edit-nv) keeps a
  TOML document's exact bytes across an edit, which is the thing this
  package deliberately does not do.
- [json-nv and the standard library's `std.json`](https://novo-lang.org/packages/jsonpath-nv)
  hold the values HCL's JSON syntax is read from and written to.
- [config-nv](https://novo-lang.org/packages/config-nv) layers several
  configuration sources over each other once each has been read.

## Test vectors

The normative sources are the HCL native syntax specification and the
HCL JSON syntax specification.

The oracle is **HCL's own conformance suite**, `specsuite` in the
HashiCorp repository: a directory of source files each paired with the
values it should produce and the diagnostics it should raise, which
both the Go implementation and the Rust one are measured against. The
cases in this package's suite are reduced from the specification's
examples and from that suite, and the whole of `specsuite` becomes a
generated run beside the hand suite when the implementation lands —
minus the cases whose expected value comes from evaluating a function
call, which this package refuses by design.

```bash
novo test tests/hcl_tests.nv    # the structure, the subset, both syntaxes, the writer
```

The suite asserts that a block's labels are labels and nothing more,
that attributes and blocks stay in one list in source order, that a
duplicate attribute is a parse error, that a function call is
`HclCallUnsupported` and not a syntax error, that a tuple holding a
reference is not literal, that a number keeps its digits, that the
nesting under a block type in the JSON syntax is its label count, that
a string in the JSON syntax is a template, that a formatter refuses
rather than drops what it cannot hold, and that `${` is escaped as
`$${`.

The tests compile today and fail at run, each on the
`not implemented: hcl-nv.<module>.<fn>` panic that is its body. That is
the expected state of an interface release. They turn green one at a
time as bodies land.

## Implementation status

| Item | Implemented |
| --- | --- |
| `hclvalue.HclValue`, `hclexpr.HclExpr`, `hclbody.HclBody` and the other types | the types are declared |
| `hclerror.position_of`, `.code_of`, `.is_unsupported`, `.origin`, `.line_text`, `HclFault.message` | no |
| `hclvalue.type_name`, `.number`, `.number_text`, `.string`, `.object`, `.entry` | no |
| `hclvalue.as_bool`, `.as_str`, `.as_int`, `.as_float`, `.as_tuple`, `.as_object` | no |
| `hclvalue.get`, `.lookup`, `.count_of`, `.to_source`, `.to_json`, `.from_json` | no |
| `hclexpr.kind_name`, `.is_literal`, `.value_of`, `.literal`, `.expr_entry`, `.to_source` | no |
| `hclexpr.reference`, `.ref_source`, `.ref_root`, `.references`, `.template_references`, `.has_interpolation` | no |
| `hclbody.body`, `.body_of`, `.attribute`, `.block`, `.with_body`, `.with_comments`, `.attr_with_comments`, `.append`, `.item_count` | no |
| `hclbody.attributes`, `.blocks`, `.attr`, `.lookup_attr`, `.attr_value` | no |
| `hclbody.blocks_of`, `.blocks_labelled`, `.single_block`, `.duplicate_attrs`, `.all_references`, `.all_blocks` | no |
| `hclparse.parse`, `.parse_expr`, `.is_valid`, `.unsupported`, `.parse_partial` | no |
| `hclparse.strip_heredoc_indent`, `.is_identifier` | no |
| `hcljson.flat_schema`, `.schema`, `.terraform_schema`, `.read`, `.to_body` | no |
| `hcljson.from_body`, `.write`, `.label_depth`, `.is_json_syntax` | no |
| `hclwrite.write`, `.write_indented`, `.write_block`, `.write_attr` | no |
| `hclwrite.is_canonical`, `.format`, `.label_source`, `.quote`, `.indent_width` | no |

## Licence

Apache-2.0. See `LICENSE`.

<!-- docs/writing-a-readme.md is the style guide for this page. -->
