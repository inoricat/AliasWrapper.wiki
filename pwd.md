# What is it?
From [https://en.wikipedia.org/wiki/Pwd](https://en.wikipedia.org/wiki/Pwd):
> In Unix-like and some other operating systems, the pwd command (print working directory) writes the full pathname of the current working directory to the standard output.

# Usage
Just type `pwd` and it will directly print the _current working directory_ directly to the output (without having to use `echo`).

# Implementation
## TODO

## Context
The _current working directory_ is managed by the `os` library. 

## Algorithm
1. Get the _current working directory_ (`os.getcwd()`)
2. Print to the output

## Code
[(click here to access the code snippet)](https://github.com/inoricat/AliasWrapper/blob/0ed2b5c9731c203aeab2b9231ea7364e8560e005/built_in/cd.py#L19)<br/>
<pre><code>def do_pwd(args: str):
    sh.print(f"{os.getcwd()}\n")</code></pre>