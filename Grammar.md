# Grammar

A program is defined as a single, potentially very large, expression.

Its control structure is shown below in Backus–Naur form, where '*' means zero or more, '+' means one or more, and '?' means zero or one. Grouping is done by square brackets. Anything between quotes are the literal characters of the syntax.

```svg
<expr>     ::= <fun-def>
             | <call>
             | <let>
             | <if>
             | <binary>
             | <unary>
             | <value>
```

```svg
<fun-def>   ::= `let' <fun-id> `=' <lambda> `in' <expr>

<call>      ::= <prf> <expr>+
              | <fun-id> <expr>+
              | <lambda> <expr>+

<let>       ::= `let' <var-id> `=' <expr> `in' <expr>

<if>        ::= `if' <expr> `then' <expr> `else' <expr>

<binary>    ::= <expr> <binary-op> <expr>

<unary>     ::= <unary-op> <expr>

<value>     ::= <const>
              | <vector>
              | <var-id>

<lambda>    ::= `\' <var-id> `.' <expr>
```

The formal definitions for the remaining symbols are:

```svg
<const>     ::= `-'? <digit>+ [`.' <digit>+]?

<vector>    ::= `[' [<vector> [`,' <vector>]*]? `]'
              | `[' [<const> [`,' <const>]*]? `]'

<var-id>    ::= [<alpha> | `_'] [<alpha> | <digit> | `_']*

<fun-id>    ::= [<alpha> | `_'] [<alpha> | <digit> | `_']*

<prf>       ::= `sel'
              | `shape'
              | `dim'

<binary-op> ::= `+' | `-' | `*' | `/'
              | `=' | `!=' | `<' | `<=' | `>' | `>='

<unary-op>  ::= `-' | `!'
```