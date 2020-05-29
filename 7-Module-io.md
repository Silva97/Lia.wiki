This module declares procedures to do input and output.

### Requires
- `$/lia`
- `$/var`

# putn
`proc putn`

Prints the number at register `rc` to output in signed decimal format.

# readn
`proc readn`

Reads an line from input and converts to number, using signed decimal format. The procedure returns the converted number at `ss` and `rd` registers.

# Example
```
[import "$/lia", "$/var", "io"]

say "Inserts your age: "
call readn
mov rc, ss

set re, 255
iadd re, 110
mul rc, re

say "Your have approximately "
call putn
say " days of life.\n"
```