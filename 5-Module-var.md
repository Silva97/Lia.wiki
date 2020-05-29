This module declares commands to make a stack frame reserving space to local variables. The `rk` register is used to preserve the base address of the stack frame.

> At 'ases' target, these instructions have side effects with `ra`, `rb`, and memory pointed by `dp`.

The module is inside the target folder, import it using `$`:
```
[import "$/var"]
```

### Requires
- `var`

# alloc and free
`alloc x:i`  
`free  x:i`

The command `alloc` allocates `x` cells to variables, and `free` is used to free the `x` cells. You can use these commands to creates and destroys the stack frame. For example if you allocate 5 cells, the variables of index `0` to `4` can be used inside these stack frame.

If you try free a stack frame of different size that be allocated by `alloc`, the behavior is undefined. Try reads or modify a variable outside the boundary of the stack frame is also a undefined behavior.
```
proc example
  alloc 5

  # Use variables here...

  free 5
endproc
```

The `alloc` command pushes the latest value of the `rk` register, and `free` restores its value. It's not necessary to manually preserve the register to preservers a previous stack frame.

### Side-effects:
- `ra`, `rb` and `rk`.

# getvar
`getvar x:r v:i`

Gets the value of variable `v` and writes in the `x` register.

# movvar and setvar
`movvar v:i x:r`  
`setvar v:i x:i`

The commands set the value of a variable to the register (`movvar`) or the immediate value (`setvar`).

### Side-effects:
- `ra` and `rb`

# outvar and invar
`outvar v:i`  
`invar  v:i`

The `outvar` outputs the value of the variable `v` like a character, the `invar` gets the input of one character and saves in the variable.