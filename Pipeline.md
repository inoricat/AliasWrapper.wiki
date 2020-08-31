# What is it?
From [https://en.wikipedia.org/wiki/Pipeline_(Unix)](https://en.wikipedia.org/wiki/Pipeline_(Unix)):
> All widely used Unix shells have a special syntax construct for the creation of pipelines. In all usage one writes the commands in sequence, separated by the ASCII vertical bar character `|` (which, for this reason, is often called "pipe character"). The shell starts the processes and arranges for the necessary connections between their standard streams (including some amount of buffer storage).

# Usage
From [https://en.wikipedia.org/wiki/Pipeline_(Unix)](https://en.wikipedia.org/wiki/Pipeline_(Unix)):
> The standard shell syntax for anonymous pipes is to list multiple commands, separated by vertical bars ("pipes" in common Unix verbiage):<br/>
> `process1 | process2 | process3`
>
> For example, to list files in the current directory (ls), retain only the lines of ls output containing the string "key" (grep), and view the result in a scrolling page (less), a user types the following into the command line of a terminal:<br/>
> `ls -l | grep key | less`

# Implementation
## TODO
* Error checking

## Context
This is the order that cmd makes the calls during the `cmdloop()`:
1. `preloop()`
2. `precmd()`
3. `onecmd()`
    1. `parseline()`
    2. `do_`cmd`()`
4. `postcmd()`
5. `postloop()`

## Algorithm
It is actually fairly simple:
1. Create a buffer variable to store the output of each command
2. Use a custom print function to store that command output into the buffer (instead of printing it through the stdout)
3. Separate the line by the pipelines (if any)
4. Execute from left to right, including the buffer as input of the next command
5. Print whatever is left in the buffer

## Code
It's in `parseline()` where we have decided to place the logic to execute pipelines:<br/>
[(click here to access code snippet)](https://github.com/inoricat/AliasWrapper/blob/0d5e67d9fe2c2e774b4fa701c78e683d96026e0c/main.py#L278)<br/>
<pre><code>def parseline(self, line):
    if '|' in line:
        return 'pipe', line.split('|'), line

    return cmd.Cmd.parseline(self, line)</code></pre>


So that bit of code does the step 3 of the algorithm. It returns the line as an input to the function pipe, which does all the heavy lifting:<br/>
[(click here to access the code snippet)](https://github.com/inoricat/AliasWrapper/blob/0d5e67d9fe2c2e774b4fa701c78e683d96026e0c/main.py#L239)<br/>
<pre><code>def do_pipe(self, args):
    buffer = None
    for arg in args:
        s = arg
        if buffer:
            s += ' ' + buffer
        self.onecmd(s)
        buffer = self.output</code></pre>

This completes step 4 of the algorithm. 

Whatever is left in the `self.output` variable (the output buffer), is printed in the `postcmd()` function after checking that it has something stored with this bit of code:<br/>
[(click here to access the code snippet)](https://github.com/inoricat/AliasWrapper/blob/0d5e67d9fe2c2e774b4fa701c78e683d96026e0c/main.py#L263)<br/>
<pre><code>if hasattr(self, 'output') and self.output:
    self.stdout.write(self.output)
    self.output = None</code></pre>

_(Updated as of 01/09/2020)_