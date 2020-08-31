# What are they?
From [https://en.wikipedia.org/wiki/Shell_builtin](https://en.wikipedia.org/wiki/Shell_builtin):
> In computing, a shell builtin is a command or a function, called from a shell, that is executed directly in the shell itself, instead of an external executable program which the shell would load and execute.

However, on this shell all modules, extra or built in, are loaded at startup. This is a possible optimization we could do.

# List of built-in commands
| | | Shell builtins | | | |
|---|---|---|---|---|---|
| alias | cd | echo | test | unset | wait |