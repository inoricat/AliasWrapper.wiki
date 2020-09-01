# What is it?
From [https://en.wikipedia.org/wiki/Cat_(Unix)](https://en.wikipedia.org/wiki/Cat_(Unix)):
> `cat` is a standard Unix utility that reads files sequentially, writing them to standard output. <br/>
The name is derived from its function to concatenate files.

# Usage
`cat [options] [file_names]`

Please, [click here](https://en.wikipedia.org/wiki/Cat_(Unix)#Options:~:text=Options%5Bedit%5D,Example%20of%20some%20cat%20options%3A%5B4%5D) to check the options fot the `cat` command

# Implementation
## TODO
* Check for read permissions (`try`/`catch`)
* No parameters are currently implemented (but the `-n` option)

## Context

## Algorithm
1. For each file in the arguments, read each line
2. Store each line in a global string
3. Between each file, add two blank lines
4. Before returning, print the string to the output

## Code
[Click here to access the code snippet](https://github.com/inoricat/AliasWrapper/blob/0ed2b5c9731c203aeab2b9231ea7364e8560e005/extras/cat.py#L4)