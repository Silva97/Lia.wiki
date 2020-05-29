`lia` is the main module of the Lia language, this declares commands to do basic operations.  
> To 'ases' target some of these commands have side effects modifying the value of the registers `ra`, `rb` and the memory pointed by `dp`.

This modules it is inside the target folder, to import it just use `$` character:
```
[import "$/lia"]
```

# set
`set x:r y:i`

Sets the value of `x` register to an immediate value `y`, example:
```
set ra, 5
set rb, 'x'
```

# mov
`mov x:r y:r`

Copies the value of the `y` register to `x` register, example:
```
mov rc, rd
```

# chg
`chg x:r y:r`

Exchanges the values of the `y` register with `x` register. The `y` register is defined to the value of `x`, and `x` will be defined to the original value of the `y` register.
```
chg ra, rb
```

### Side-effects:
- Memory pointed by `dp`

# add/iadd
`add  x:r y:r`
`iadd x:r y:i`

Adds the value of the `x` register with the value of the `y` operand. The `add` commands receive a register at second operand, and `iadd` receives an immediate value.
```
add rc, rd
iadd rc, 3
# rc += rd + 3
```

### Side-effects:
- `ra`

# sub/isub
`sub  x:r y:r`
`isub x:r y:i`

Same as command above, but do subtraction operation.

# mul/imul
`mul  x:r y:r`
`imul x:r y:i`

Multiplies `x` register by the value of the `y` operand.
```
imul rc, 5
```

### Side-effects:
- `ra` and `rb`
- Memory pointed by `dp`

# div/idiv
`div  x:r y:r`
`idiv x:r y:i`

Divides `x` register by the value of the `y` operand. The `ra` register is defined as the modulus of the division operation.
```
idiv rc, 5
```

### Side-effects:
- `rb`
- Memory pointed by `dp`

# pow/ipow
`pow  x:r y:r`  
`ipow x:r y:i`

Calculates the exponentiation of the `x` register by the `y` operand.
(<img src="https://render.githubusercontent.com/render/math?math=x^y">)

```
ipow rc, 5
```

### Side-effects:
- `ra`, `rb` and `rl`
- Does some push and pop operations

# do..while
```
do
  # Commands here...
whilez # or whilenz
```

These commands create a do..while loop. The `do` command pushes the address of the next instruction, and `whilez` jumps to the address if `ss` is zero. The `whilenz` do the same thing, but if `ss` is not zero.

```
set rc, 5
do
  iout 'x'
  dec rc
whilenz
```

### Side-effects:
- `rl`
- Pushes a value to stack


# cl1 and cl2
`cl1 r:p x:i`  
`cl2 r:p x:i y:i`

The `cl1` calls a procedure and sets the first argument to second operand, and `cl2` sets first and second arguments to the procedure. The arguments are defined to `rc` and `rd` registers, respectively.

```
proc double
  imul rc, 2
  ret rc
endproc

cl1 double, 5
mov ra, ss
```

# grt/igrt
`grt  x:r y:r`  
`igrt x:r y:i`

Compares `x` and `y`, if `x` is greater than `y` sets `ss` register to zero. Otherwise sets to a nonzero value.
```
igrt rc, 5
ifz set rc, 0
```

### Side-effects:
- `ra` and `rb`
- Memory pointed by `dp`

# equ/iequ
`equ  x:r y:r`  
`iequ x:r y:i`

Compares `x` and `y`, if `x` is equal `y` sets `ss` register to zero. Otherwise sets to a nonzero value.
```
iequ rc, 5
ifz set rc, 0
```

### Side-effects:
- `ra`

# in
`in x:r`

Reads one character from the input and saves it in `x` register.

# out/iout
`out  x:r`  
`iout x:i`

Writes the `x` character to the output.

# exit/iexit
`exit  x:r`  
`iexit x:i`

Exits from the program and sets the exit status to the `x` value.