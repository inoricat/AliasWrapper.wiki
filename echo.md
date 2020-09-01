# What is it?
From [https://en.wikipedia.org/wiki/Echo_(command)](https://en.wikipedia.org/wiki/Echo_(command)):
> In computing, echo is a command that outputs the strings it is being passed as arguments.

# Usage
`echo [options] <message>`
You can use [the pipe (`|`)](https://github.com/inoricat/AliasWrapper/wiki/Pipeline) to redirect the output or input!

# Implementation
## TODO
* No parameters are currently implemented
    * n
    * e
    * E

## Context
In previous versions of this repository (as of 01/09/2020 is still in the master branch), echo directly writes to the stdout. This, however, had to be changed to introduce the pipes.

_Note: I can't remember why '"' are deleted... it must be for some reason_

## Algorithm
1. Print the arguments as-is

## Code
<pre><code>def do_echo(args: str):
    args_processed = args.replace("\"", "")
    sh.stdout.write(f"{args_processed}\n")

    return 0</code></pre>