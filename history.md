# What is it?
From [https://en.wikipedia.org/wiki/History_(command)](https://en.wikipedia.org/wiki/History_(command)):
> In computing, various shells maintain a record of the commands issued by the user during the current session. The history command works with the command history list. When the command is issued with no options, it prints the history list. Users can supply options and arguments to the command to manipulate the display of the history list and its entries. The operation of the history command can also be influenced by a shell's environment variables. For example, an environment variable can be set to control the number of commands to retain in the list.

# Usage
The history command has the following syntax in bash:<br/>
* `history [-c] [-d offset] [n]`<br/>
* `history -awrn [filename]`<br/>
* `history -ps arg [arg...]`<br/>

However, on this implementation, you can only call `history`, with no arguments, and it will display all the command history from the first command ever inputted to the last one (it is persistent between sessions).

# Implementation
## TODO
* No parameters are currently implemented
* A **lot** of optimization
   * In the `__init__` function
   * In the `do_quit` function

_Note: I did not know that using the console to run the python script, it lets you use the up arrow key to load previous commands, so I started implementing it. Inside `__init__`, the entire command history is loaded into memory only to rewrite it entirely on exit... unnecessary!_

## Context
I am not sure if cmd has support for persistent command history or not... So I decided to implement it from scratch. The presistent file is stored in the starting working directory as a file called "_.bash_history_", same as in linux.

## Algorithm
1. At the start, get the last command's number and add 1 to it.
2. In `postcmd()`, append a line to the temporal history: `"\t" + command_number + "\t" + command + "\n"`.
3. On exit, append the temporal history to the _.bash_history_ file.

_Note: as mentioned above, this is not the exact algorithm used in the current implementation_

## Code
Click to view the code:
* [In `__init__`](https://github.com/inoricat/AliasWrapper/blob/0ed2b5c9731c203aeab2b9231ea7364e8560e005/main.py#L176)<br/>
* [In `post_cmd()`](https://github.com/inoricat/AliasWrapper/blob/0ed2b5c9731c203aeab2b9231ea7364e8560e005/main.py#L101)<br/>
* [In `do_quit()`](https://github.com/inoricat/AliasWrapper/blob/0ed2b5c9731c203aeab2b9231ea7364e8560e005/main.py#L35)
