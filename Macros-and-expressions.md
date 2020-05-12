# Macros
```
[macro macro_name(list-of-tokens) = body]
```

Macros is another method to extends the Lia's power. Based on Rust macros, the Lia macros expect a sequence of tokens to be captured and expanded inside your body. Let's see the simplest example:

```
[macro name = "Luiz Felipe"]

say "Hi " name "!\n"
```

If your macro doesn't receive a sequence of tokens, the parenthesis is optional. The next code is the same above:
```
[macro name() = "Luiz Felipe"]

say "Hi " name() "!\n"
```

The version without parenthesis is a syntactic sugar to make it more readable.
The macro body, before the `=`, is a sequence of tokens that be expanded in the exact location where the macro is invoked. You can get some tokens inside the parenthesis and expand it in the body. The possible types is:

| Type name |       Description      |
|   :---:   |          :---:         |
|    str    |     A string token     |
|    char   |   A character token    |
|   number  | A literal number token |
|     id    | A identification token |
|    reg    |    A register name     |

Example:
```
[macro println(txt: str) =
  say txt "\n"
]

println("Hello World!")
```

Don't get confused because C macros, it's not a sequence of arguments. Macros in Lia is more powerful than it.
The mentioned tokens are used to specify the type of a named token. Like the example above you, can refer to a named token and its be expanded in the body of the macro.
But you can specify any other token as unnamed token, putting it like a literal character. Simplest example:

```
[import "lia"]

[macro eval(x: reg '+' '=' y: reg) =
 add x, y
]

set rc, 50
set rd, 15
eval(rc += rd)

out rc    # Prints 'A'
iout '\n'
```

Unnamed tokens can be any of the characters below:
|      |      |      |      |
| :--: | :--: | :--: | :--: |
| `;`  | `[`  | `]`  | `:`  |
| `,`  | `=`  | `+`  | `-`  |
| `*`  | `/`  | `%`  | `\\` |
| `>`  | `<`  | `$`  | `&`  |
| `\|` | `!`  | `?`  | `(`  |

Note: It's technically possible to use `(` like an unnamed token, but it's confusing and I don't recommend the usage.

## Macros' variants
A macro can have infinity variants, any variant must expect a different sequence of tokens. Completing the example above, we can make the 'eval' macro more useful:

```
[import "lia"]

[macro eval(x: reg '+' '=' y: reg) =
 add x, y
]

[macro eval(x: reg '-' '=' y: reg) =
 sub x, y
]

set rc, 50
set rd, 17
eval(rc += rd)
out rc    # Prints 'C'

set rd, 2
eval(rc -= rd)
out rc    # Prints 'A'

iout '\n'
```

Redeclaring a macro with the same name but a different sequence of tokens create a variant of the macro.