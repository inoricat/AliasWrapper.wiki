# What is it?
From [https://stackoverflow.com/questions/what-is-the-purpose-of-&&-in-a-shell-command](https://stackoverflow.com/questions/4510640/what-is-the-purpose-of-in-a-shell-command):
> In shell, when you see <br/>
> `$ command one && command two`<br/>
> The intent is to execute the command that follows the && only if the first command is successful. This is idiomatic of Posix shells, and not only found in Bash.

# Usage
Concatenate two commands with the ` && ` symbol. As shown above:<br/>
`$ command one && command two`

# Implementation
## TODO
* Error checking
* Full support for logical operations (`test`)
* Stop if one command is not successful

## Context
The function `precmd()` is called before `onecmd()` (the function that actually executes the commands)

## Algorithm
1. Get as an array all the commands (split by `&&`)
2. Add all the commands in order (except the first one) to the execution queue
3. Execute the first command
4. ? (TODO)

## Code
[(click here to access code snippet)](https://github.com/inoricat/AliasWrapper/blob/3f0c5afd4ee84af51c4fbf65119dd8ebf83fa49a/main.py#L227)
<pre><code>if "&&" in line:
   split = line.split("&&")
   for command in split[1:]:
       self.cmdqueue.append(command)

   return split[0]</code></pre>
