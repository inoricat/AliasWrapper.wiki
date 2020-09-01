# What is it?
From [https://en.wikipedia.org/wiki/Ls](https://en.wikipedia.org/wiki/Ls):
> `ls` is a command to list computer files in Unix and Unix-like operating systems.

# Usage
From [https://en.wikipedia.org/wiki/Ls](https://en.wikipedia.org/wiki/Ls):
> When invoked without any arguments, ls lists the files in the current working directory.


There are a lot of parameters you can give the command, for example `ls -a` to show hidden files aswell. <br/>
Also, you can give it a directory as an extra argument and it will output the files inside it, for example `ls -a /etc`

# Implementation
## TODO
* Error checking
* Support for all the parameters
  * d
  * F
  * i
  * l
  * [a, h, s] (one of them at a time)
  * r
  * R
  * s
  * S
  * t
  * X

## Context
Currently, the only implemented parameter is 'a' (`ls -a`)

## Algorithm
1. Make a list with all the parameters (if any)
2. Iterate over all the files of the directory
3. For each file, use the parameter list to calculate if it should be shown and the extra information
4. Print

## Code
All the code is inside the [extras/ls.py](https://github.com/inoricat/AliasWrapper/blob/master/extras/ls.py) file.