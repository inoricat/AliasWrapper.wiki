# What is it?
From [https://en.wikipedia.org/wiki/Test_(Unix)](https://en.wikipedia.org/wiki/Test_(Unix)):
> `test` is a command-line utility found in Unix-like operating systems that evaluates conditional expressions.<br/>
> `test` was turned into a shell builtin command in 1981 with UNIX System III and at the same time made available under the alternate name `[`

This last line is important: in the current implementation, only `test` is supported, `[` is not implemented (yet).

# Usage
`test expression`<br/>
or<br/>
`[ expression ]` <- (unimplemented)

For a complete list of arguments, please check out [this website: https://en.wikipedia.org/wiki/Test_(Unix)](https://en.wikipedia.org/wiki/Test_(Unix)#Arguments:~:text=All%20remaining%20arguments%20return%20true%20if,and%20the%20condition%20specified%20is%20true.)

# Implementation
## TODO
* Support for the `[ expression ]`
* String tests are not implemented yet
* Testing every possible argument and output...

## Context
Analyzing thisd command is actually pretty difficult because depending on the operation, the syntax changes. That is why we use regex to determine the type of test to apply.

## Algorithm
1. Detect the type of test
2. Evaluate the expression with the appropiate parameters
3. Return:
   * 0 if true
   * 1 if false
   * &gt;1 if error

## Code
You can find all the code inside [built_in/logic.py](https://github.com/inoricat/AliasWrapper/blob/0ed2b5c9731c203aeab2b9231ea7364e8560e005/built_in/logic.py#L92)