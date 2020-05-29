This module declares commands to use [ANSI escapes] to sets the color of the prompt and clear the terminal.  
This module is inside the target folder. To import:

```
[import "$/ansi"]
```

# attr
`attr x:s`

Sets the attribute of the text to `s` string. The operand `s` will be concatenated as `\x1b[ S m` of the escape.
```
attr "91"   # Sets foreground attribute to bright red
```

# atrdef
`atrdef`

Sets the attribute to default value.

# fgcolor and bgcolor
`fgcolor x:r`  
`bgcolor x:r`

The `fgcolor` sets the foreground attribute to `x` register (`0`..`9`), and `bgcolor` sets the background attribute.

### Side-effects:
- `ra` and `rb`

# clear
`clear`

Clears the terminal, printing the `\x1b[H\x1b[2J` escape sequence.

# print
`print x:s s:s`

Prints the string `s` in the output using `x` attribute, and prints a break line at the final of the string.
```
[import "$/lia", "$/ansi"]

[macro name = "Felipe"]

print "31;43", "Hi " name "!"
```

[ANSI escapes]: https://en.wikipedia.org/wiki/ANSI_escape_code