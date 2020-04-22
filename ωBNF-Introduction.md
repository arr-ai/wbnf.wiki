# ωBNF: The ultimate grammar

ωBNF is a new grammar syntax designed with a more complete set of operators than
most BNF syntaxes. The intent is to provide operators for all binary operations
such that neither input term must be repeated.

Grammars written in ωBNF are more compact than most other grammars and the ASTs
produced by the implementation are shallower (fewer layers to wade through to get
to the leaves) and semantically richer than those produced by other systems. This
makes it remarkably easy to author ωBNF grammars and and to write code that
consumes the ASTs. In most cases, it will be easier to work with the AST directly
than to translate it into custom data structures.

This document describes the grammar syntax as implemented by the package in this
repository, with the exception of some unimplemented elements, which are
denoted `// TODO: ...` in the grammar.

## Grammar

ωBNF is self-hosting:

```text
// Non-terminals
file    -> grammar EOF;
grammar -> prod:";",;
prod    -> IDENT "->" term+;
term    -> (@
            ("[" grammar "]")?  // TODO: scoped subgrammar
           ):op=">"
         > @:op="|"
         > @+
         > @:"&"  // TODO: join
         > @ ("~" @)  // TODO: difference
         > named (op=/{[?*+]} | minmax | delim)* [
             named  -> (name backref? | backref name?)? atom [
                         name -> ref "=";
                         backref -> `\` name;  // TODO: back-references
                       ];
             minmax -> "{" ((min=INT? "," max=INT?) ~ "," | exact=INT) "}";
             delim  -> op=/{<:|:>?}
                       // TODO: minmax delim
                       ("{" (min=INT "," max=INT? | exact=INT) "}")?
                       allow_leading=","?
                       sep=named
                       allow_trailing=","?;
           ];
atom    -> `\`? ref | STR | RE | "(" term ")" | "(" ")";
ref     -> IDENT ~ /{\.\w*};  // TODO: Currently, IDENT is used in lieu of ref.

// Terminals
IDENT   -> /{@|[A-Za-z_\.]\w*};
STR     -> /{"(?:\\.|[^\\"])*"|'(?:\\.|[^\\'])*'|‵(?:‵‵|[^‵]*)‵};
INT     -> /{\d+};
RE      -> /{/{((?:\\.|[^\\\}])*)\}};
COMMENT -> /{//.*$|(?s:/\*(?:[^*]|\*+[^*/])\*/)};
EOF     -> /{\Z};

// Special
.wrapRE   -> /{\s*(())};  // TODO: double-parens for the substitution site
.wrapTERM -> COMMENT (());  // TODO: term wrapping; comments anywhere
```

Of course, it might help to understand the constructs in order to be able to
read this grammar to begin with.

## Syntax rules

### grammar, stmt, comment

```text
grammar -> prod+;
```

A production defines a term that can be referred to from other parts of a
grammar. There is no root production in a grammar. Any production can be used to
parse some content.

### prod: `a -> b c`

```text
prod    -> IDENT "->" term+ ";";
```

A production defines a term that can be referred to by. Any production can be
used to parse some content.

### term

```text
term    -> (@
            ("[" grammar "]")?  // TODO: scoped subgrammar
           ):op=">"
         > @:op="|"
         > @+
         > @:"&"  // TODO: join
         > @ ("~" @)  // TODO: difference
         > named (op=/{[?*+]} | minmax | delim)* [...];
```

A term defines a set of patterns that describe the structure of some language.

#### Precedence stack: `prod -> a > b > c;`

The above grammar depicts a `term` roughly as a set of lines with a `>`
separating some elements. The `>` operator denotes a precedence stack. Earlier
elements have a lower precedence than later ones.

In each part, any reference to @ is actually a reference to
the next level down in the stack.

Precedence stacks are in fact a shorthand for multiple mutually referential
productions. E.g.: the following forms are roughly equivalent:

```text
// Conventional                | // Precedence stack
expr -> add;                   |
add  -> mul:"+";               | expr -> @:"+"
mul  -> neg:"*";               |       > @:"*"
neg  -> "-"? atom;             |       > "-"? @
atom -> /{\d+} | "(" expr ")"; |       > /{\d+} | "(" @ ")";
```

The only material difference is that, in the conventional form, every term
belongs to a production and can therefore be parsed independently. This isn't an
issue in practice, since you rarely want to parse from, say, `mul` down in the
expression grammar example. You can always start at `expr` and still recognize
multiplicative expressions. Also, in the event that you do need to refer into
the stack, it's relatively straightforward to break it somewhere in the middle:

```text
expr   -> @:"+"
        > @:"*"
unary: -> "-"? @
        > \{\d+} | "(" @ ")";
slice  -> expr[unary];
```

And ultimately the conventional form is still available in ωBNF.

In future, ωBNF might allow named stack levels:

```text
expr   -> @:"+"
        > @:"*"
unary=  > "-"? @
        > \{\d+} | "(" @ ")";
slice  -> expr[unary];
```

#### Scoped sub-grammar: `a -> b [ b -> c a; ];`

Additionally, each layer of a stack may have a sub-grammar associated with it.
This is a scoping construct. Only the parent layer and the sub-grammar itself
may refer to productions within the sub-grammar. The sub-grammar may refer to
any production the parent can.

Sub-grammars may nest arbitrarily deeply.

#### One-of: `a | b | c`

Terms separated by `|` are alternatives. A matching against either side will
result in  a successful parse. E.g.: `"A" | "B" | "C"` will parse any of the
letters A, B or C.

While most operators will find the longest match, one-of tries each of its
sub-terms in order of appearance and resolves to the _first_ successful match.

#### Sequence: `a b c`

Adjacent terms will match sequentially. For instance `"A" "B" "C"` will match
ABC while `"A" ("B" | "C")` will match AB and AC.

##### Join: `a & b & c`

Join matches the longest sequence that all of its terms match.

##### Difference: `IDENT ~ keyword`

The expression `a ~ b` matches the longest sequence that `a` matches but `b`
doesn't. An important distinction is that it doesn't first find the longest
match for `a` and then fail if `b` doesn't match it. For example, the
expression `aa? ~ aa` won't match `aa` and would thus fail if the longest
`a` match was used to match `b`. But it does match, because the prefix `a`
satisfies the definition. It matches `a` and doesn't match `b`.

#### Named term: `foo=a` `\foo=a`

```
             named  -> (name backref? | backref name?)? atom [
                         name -> REF "=";
                         backref -> `\` name;  // TODO: back-references
                       ];
```

A named term has no semantic significance. It used to label certain terms for
easier reference in code that consumes parser output. The details of how named
terms work are outside the scope of this document.

A `\` in front of a name denotes a back-referencing target. Such names are
available for back-references to refer to but won't appear in the output AST.

### Atoms

```text
atom    -> `\`? REF | STR | RE | "(" term ")" | "(" ")";
ref     -> IDENT ~ /{\.\w*};  // TODO (Currently, IDENT is used in lieu of ref.)
```

#### Identifier: `foo`, `.bar`

An identifier such as `expr` represents a production name.

#### Ref: `foo` `\foo`

A ref refers to a production by name. It cannot start with `.`, since these names
are reserved for pseudo-productions that cannot be referenced.

A `\`-prefixed ref is a back-reference to a prior instance of the same name. It
will only match the same pattern as the referenced name matched. E.g.:
`delim=/{[!@]} ident+ \delim` will match `! a b !` and `@ a b @` but not `! a b @`.

#### String: `"struct"`

A string matches an exact string, e.g. `"int"` or `"+"`. String syntax is
fairly close to Go string syntax:

```go
double quotes: "abc"  // " must be escaped as \". Other escapes work as usual.
single quotes: 'abc'  // ' must be escaped as \'. Other escapes work as usual.
back-quotes:   `abc`  // ` must be escaped as ``. Other escapes not supported.
```

#### Regular expression: `/{[0-9]+}`

A regular expression, or regexp, matches strings conforming to a
pattern, e.g.: `/{[a-z]+}`. [RE2 Syntax][1] describes the syntax for regular
expressions.

#### Parentheses: `(a b c)`

A parenthesised expression is useful for grouping terms in a way that
precedence doesn't naturally follow, e.g.: , e.g. `("A" | "B") "C"`. With
parentheses, this matches AC and BC. Without them, it would match A and BC.

#### Empty: `()`

A parenthesised expression with nothing inside it matches the empty
sequence.

#### Optional: `annotation?`

Optional quantifiers match zero or once instance of the associated term. E.g.:
`"A"?` matches the empty string or A.

#### Repetition: `a*` `a+` `a{2, 4}`

```
         > named (op=/{[?*+]} | minmax | delim)* [
             ⋮
             minmax -> "{" ((min=INT? "," max=INT?) ~ "," | exact=INT) "}";
```

Repetition quantifiers match repeated sequences:

2. `a*` matches zero or more repetitions of `a`. E.g., `"A"*` matches the empty
   string or A, AA, AAA, ...
3. `a+` matches one or more repetitions of `a`. E.g., `"A"+` matches A, AA, AAA,
   ...
4. `a{m,n}` matches a sequence of between _m_ and _n_ `a`s, inclusive. E.g.,
   `"AB"{2, 3}` matches AB, ABAB and ABABAB.
    - `a{m,}` matches at least _m_ `a`s.
    - `a{,n}` matches at most _n_ `a`s.
    - `a{n}` matches at exactly _n_ `a`s.

All repeat quantifiers are greedy, consuming as much input as they can.

#### Delimitation: `expr:","`

```
         > named (op=/{[?*+]} | minmax | delim)* [
             ⋮
             delim  -> op=/{<:|:>?}
                       // TODO: minmax delim
                       ("{" (min=INT "," max=INT? | exact=INT) "}")?
                       allow_leading=","?
                       sep=named
                       allow_trailing=","?;
```

Delimitation quantifiers match repeated terms with a delimiter separating each
one.

1. `a:b` matches a sequence of `a` delimited by `b`. E.g., `"A":"+"` matches A,
   A+A, A+A+A, ...
    - There is no left-to-right or right-to-left precedence defined for `a:b`.
      The output of parsing a delimited sequence is simply a flat list of `a`s
      and `b`s., E.g.: `/{[a-z0-9]}:("="|"!="|"<="|"<"|">"|">=")` will match
      `0<=x<10`.
    - This may be changed as follows:
        - `a:>b` triggers left-to-right precedence. `/{\d}:>"+"` will match
          `1+2+3+4` and output them as binary groups: `(((1+2)+3)+4)`.
        - `a<:b` triggers left-to-right precedence. `/{\d}:>"**"` will match
          `x**y**z` and output `(x**(y**z))`.
2. The following variants of `a:b` support limitations on run-length:
    - `a:{n}b` matches exactly _n_ occurrences of `a`.
    - `a:{m,n}b` matches at least _m_ and at most _n_ occurrences of `a`.
    - `a:{m,}b` matches at least _m_ occurrences of `a`
    -  _m_ and _n_ must be greater than zero.
2. The following variants of `a:b` are defined to allow leading and/or
   trailing delimiters:
    - `a:,b` allows the sequence to start with `b`.
    - `a:b,` allows the sequence to end with `b`.
    - `a:,b,` allows the sequence to start and/or end with `b`.
    - These variants exist primarily for completeness, so that every possible
      operation of two terms can be expressed without repeating either term. For
      instance, `a:b` can be written as `a(ba)*`, but this requires `a` to be
      repeated.
    - One practical use is optional trailing commas, e.g.: `params ->
      expr:",",`, or optional leading +/-: `add -> mul:,/{[-+]}`
3. Any combination of precedence adjustments, run-length limitations and
   leading/trailing optionality may be applied in that order, e.g.:
   `"A":>{1,3},"*"` will match `A` and `A*A`. It will also match `A*A*A` and
   will output `(A*A)*A`. It will even match `*A*A*A` and will output
   `(((∅*A)*A)*A)` (`∅` denotes a missing value).

All delimited quantifiers are greedy, consuming as much input as they can.

### Terminals

```text
IDENT   -> /{[A-Za-z_\.]\w*};
STR     -> /{"(?:\\.|[^\\"])*"|'(?:\\.|[^\\'])*'|‵(?:‵‵|[^‵]*)‵};
INT     -> /{\d+};
RE      -> /{/{((?:\\.|[^\\\}])*)\}};
COMMENT -> /{//.*$|(?s:/\*(?:[^*]|\*+[^*/])\*/)};
EOF     -> /{\Z};
```

There is no formal distinction between terminals and non-terminals. They're just
a bunch of recurring regexps with a convention of being written in all
uppercase.

#### Comment: `// This is a comment`

A comment can be either a single line comment:

```c++
// This is a comment.
```

or a delimited comment:

```c++
/* This comment flows onto
   multiple lines. */
```

Delimited comments may appear anywhere in a ωBNF grammar but cannot be nested.

### Pseudo-productions

```
.wrapRE -> /{\s*(())};  // TODO: double-parens for the substitution site
.wrapTERM -> COMMENT (());  // TODO: term wrapping; comments anywhere
```

The following aren't real productions. They offer a way to invoke parser
transforms defined in the host environment.

#### .wrapRE

`.wrapRE` must hold a single regexp term with a `(())` somewhere inside it. This
is used as a substitution point to wrap
every other regexp that appears in the grammar. The sterotypical usage is as in
the ωBNF grammar itself, where it is used to tweak all other regexps so that
they skip all whitespace (outside strings and regexps, that is).

#### .wrapTERM

`.wrapTERM` is a production with `(())` somewhere inside it. This is used as a
substitution point for every RE or STR terminal in the grammar. For example, if
the production is `.wrapTERM -> COMMENT (())`, then every RE, term, will
be replaced by (COMMENT term); likewise for every STR term.

## Samples

### XML

The following is a very simplified version of XML syntax expressed in ωBNF:

```text
xml  -> "<" NAME attr* ">" xml* "</" \NAME ">" | CDATA=/{[^<]+};
attr -> NAME "=" value=/{"[^"]*"};
NAME -> /{[A-Za-z_:][-A-Za-z0-9._:]*}
```

[1]: https://github.com/google/re2/wiki/Syntax
