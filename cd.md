# What is it?
From [https://en.wikipedia.org/wiki/Cd_(command)](https://en.wikipedia.org/wiki/Cd_(command)):
> The `cd` command, also known as `chdir` (change directory), is a command-line shell command used to change the current working directory in various operating systems. It can be used in shell scripts and batch files.

# Usage
`cd <path>`

You can use relative as well as absolute paths. There are a couple symbols you can use such as '~' and '.', feel free to take a look to the wiki link above.

# Implementation
## TODO
* Does not recognize the symbols such as '~'
* No parameters are currently implemented
    * L
    * P
    * e
    * @

## Context
The "current directory" (cwd) is managed by the library "os".

## Algorithm
1. Try to change directory to the given one
2. If an exception occurs, the directory is unreacheable or does not exist (raise an error and exit status is 1)

## Code
You can check the code inside built_in/cd.py:<br/>
[(click here to access the code snippet)](https://github.com/inoricat/AliasWrapper/blob/0ed2b5c9731c203aeab2b9231ea7364e8560e005/built_in/cd.py#L5)<br/>
<pre><code>def do_cd(args: str):
    n = 1
    try:
        os.chdir(args)
        n = 0
    except OSError as e:
        n = e.errno
        sh.stdout.write(f"cd: {e.strerror}\n\n")
    finally:
        return n</code></pre>