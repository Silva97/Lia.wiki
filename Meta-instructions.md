The meta-instructions in Lia start at `[` character and stops with `]`. Each instruction has a different syntax and will be processed by the compiler in a different way.

# Meta-import
```
[import "mod1", "mod2", "mod3" ...]
```
The `import` meta-instruction is used to import the content of one or more modules, the module file must have the `.lia` extension. The Lia compiler will search the module in the default path, defined paths by command line, and the local path respectively.

So, if you have a module in "modules/mymodule.lia", then you can use:
```
[import "modules/mymodule"]
```

If you don't want to specify the folder, you can set this folder to search by modules using -I option to the compiler.
```
$ lia example.lia -I modules -o output
```

You can specify various paths to search by modules using various -I options.