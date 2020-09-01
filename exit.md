# What is it?
From [https://en.wikipedia.org/wiki/Exit_(command)](https://en.wikipedia.org/wiki/Exit_(command)):
> The command causes the shell or program to terminate.<br/>
> [...]<br/>
> Typically an optional exit code can be specified, which is typically a simple integer value that is then returned to the parent process.

# Usage
Simply type `exit` and the program will terminate properly

# Implementation
## TODO
* Simple optimization

## Context
The actual command to exit the console is `quit`. However, there is a built-in alias assigned to it:<br/>
[(click here to access the code snippet)](https://github.com/inoricat/AliasWrapper/blob/0ed2b5c9731c203aeab2b9231ea7364e8560e005/main.py#L21)
<pre><code>aliases = {
   'exit': 'quit'
}</code></pre>

So you can either call quit or exit and it will execute the same order.

## Algorithm
1. Flush the remaining buffers (such as the history buffer)
2. `exit(0)`

## Code
[(click here to access the code snippet)](https://github.com/inoricat/AliasWrapper/blob/0ed2b5c9731c203aeab2b9231ea7364e8560e005/main.py#L21)<br/>
`exit(0)`, it is that simple. There is extra code in the function, but that code and its explanation belong to [the `history` command](https://github.com/inoricat/AliasWrapper/wiki/history).