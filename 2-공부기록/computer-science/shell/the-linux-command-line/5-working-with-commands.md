## What Exactly Are Commands?
- A command can be one of four dirrerent things
	- **An executable progream**
		- like files. 
		- within this category, programs can be compiled binaries such as programs written in C and C++, or programs written in scripting languages 
	- **A command built into the shell inself**
		- bash supports a number of commands internally called shell builitins
	- **A shell function**
		- Shell functions are miniature shell scripts incorporated into the environment. 
	- **As alias**
		- Aliases are commands that we can define ourselves, built from other commands. 
## Identifying Commands
### type - Display a command's type 
- the `type` command is a shell builtin that displays the kind of command the shell will execute.
### which - Display an Executable's Location
- Sometimes there is more than one version of an executable program installed on a system. 
- To determine the exact location of a given executable, the `which`command is used 
- `which` works only for executable programs, not builtins or aliases that are substitutes for actual executable programs. 

## Getting a Command's Documentation 
### help - Get help for shell Builtins(Only in Linux)
- A note on notation 
	- `cd [-L|[-P[-e]] [dir]`
		- when square brackets appear in the description of a command's syntax, they indicate optional items. 
		- A Vertical bar(|) character indicates mutually exclusive items. 
### --help - Display Usage information(Only in Linux)
- Many executable programs support a `--help`option that displays a description of the command's supported syntax and options. 
### man-Display a Program's Manual Page
- Most executable programs intended for command line use provide a formal piece of documentation called a **manual** or **man page**. 
- Man pages vary in format but generally contain those 4 properties
	- A title(the page's name)
	- A synopsis of the command's syntax
	- A description of the command's purpose
	- A listing and description of each of the command's option. 
- The "manual" that `man`displays is broken into sections and covers not only user commands but also system administration commands, programming interfaces, file formats,.... 
- ![man 매뉴얼의 섹션 구성](../../../../attachment/Pasted%20image%2020261130163841.png)
- sometimes we need to refer to a specific section of the manual to find what we are looking for.
	- `man section search_term`
	- Without specifying a section number, we will always get the first instance of a match, probably in section 1. 
### aprorps-Display Appropriate Commands
- to search the list of man pages for possible matches based on a search term. 
	- the `man`command with the -k option performs the same function as `apropos`
### whatis-Display one-line Manual Page Descriptions
- The `whatis`program displays the name and a one-line description of a man page matching a specified keyword. 
### info-Display a Program's Info Entry
- The GNU project provides an alternative to man pages for their programs, called info. 

## Creating Our Own Commands with alias
- `alias name='string'`
- `unalias command`
	- To remove an alias. 
- They vanish when your shell session ends. 