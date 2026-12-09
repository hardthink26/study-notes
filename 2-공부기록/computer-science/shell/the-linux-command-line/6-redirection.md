- **I/O redirection**
	- with this facility you can redirect the input and output of commands
- to and from files, as connect multiple commands together into powerful command **pipelines**. 
## Standard Input, Output, and Error
- Output often consists of two types
	- The program's results; the data the program is designed to produce
	- Status and error messages that tell us how the program is getting along
- ex) `ls`
	- send their results to a special file called **standard output(stdout)**
	- their status messages to another file called **standard error(stderr)**
	- By default, both stdout & stderr are linked to the screen and not saved into a disk file. 
- many programs take input from a facility called **standard input(stdin)**, which is, by default, attached to the keyboard. 
- I/O redirection allows us to change where output goes and where input comes from. 

## Redirecting Standard Output
- I/O redirection allows us to redefine where stdout goes. 
- To redirect stdout to another file instead of the screen, use the > redirection operator followed by the name of the file. 
	- It's often useful to store the output of a command in a file. 
- 만약 존재하지 않는 내용을 redirect한다면?
```zsh
choisoohyun@choisoohyuns-MacBook-Pro Projects % ls -l /bin/usr > ls-output.txt
ls: /bin/usr: No such file or directory
```
- received an error message
	- but why was the error message displayed on the screen rather than being redirected to the file?
	- the `ls` program does not send its error messages to standard output.
	- Instead, it sends its error messages to standard error, the error message was still sent to the screen. 
```zsh
choisoohyun@choisoohyuns-MacBook-Pro Projects % ls -l ls-output.txt
-rw-r--r--@ 1 choisoohyun  staff  0 11월 30 23:33 ls-output.txt
```
- And the file has zero length. 
	- this is because when redirecting output with the redirection operator, the destination file is always rewritten from the beginning. 
- if we need to actually truncate a file
```zsh
> ls-output.txt
```
- using the redirection operator with no command preceding it will truncate an existing file or create a new, empty file. 

- how can append redirected output to a file instead of overwriting the file from the beginning?
```zsh
ls -l /usr/bin >> ls-output.txt
```
## Redirecting Standard Error 
- To redirect stderr , we must refer to its **file descriptor**.
- A program can produce output on any of several numbered file streams.
- while we have referred to the first three of these file streams as standard input, output, and error, the shell references them internally as file descriptors 0, 1, and 2, respectively.
```zsh
ls -l /bin/usr 2> ls-error.txt
```
### Redirecting Standard output and standard Error to One File 
- To do this, must redirect both stdout and stderr at the same time.
- old Version
```zsh
ls -l /bin/usr > ls-output.txt 2>&1
```
- 순서가 중요합니다!!! 
```zsh
2>&1 > ls-output.txt
```
- 위 예시처럼 쓸 경우 stderr는 스크린에 나옵니다. 
- Recent Version
```zsh
ls -l /bin/usr &> ls-output.txt
```
- Append Version
```zsh
ls -l /bin/usr &>> ls-output.txt
```
### Disposing of Unwanted Output
- If we don't want output from a command
- This applies particularly to error and status messages.
- the system provides a way to do this by redirecting output to a special file called **/dev/null**
	- This file is a system device often referred to as a bit bucket, which accepts input and does nothing with it.
```zsh
ls -l /bin/usr 2> /dev/null
```

## Redirecting Standard Input
### cat: Concatenate Files
- The `cat` command reads one or more files & copies them to standard output 
```zsh
cat filename
```
- use it to display files without paging. 
- `cat`is often used to display short text files.
	- Because `cat` can accept more than one file as an argument, it can also be used to join files together. 
- if `cat`is not given any arguments, it reads from stdin, and since standard input is by default, attached to the keyboard, its waiting for us to type something. 
## pipelines
- The capability of commands to read data from standard input & send to standard output is utilized by a shell feature called **pipeline**. 
- Using the pipe operator |, the standard output of one command can be piped into the standard input of another. 
```zsh
command 1 | command 2 
```

## Filters
- Pipelines are often used to perform complex operations on data.
- it is possible to put several commands together into a pipeline.
	- the commands used this way are referred to as **filters**.
### The difference between > and | 
- put, the redirection operator connects a command with a file, while the pipeline operator connects the output of one command with the input of a second command. 
## uniq : Report or Omit Repeated Lines
- The `uniq`command is often used in conjunction with `sort`
- `uniq` accepts a sorted list of data either standard input or a single filename argument
```zsh
ls /bin /usr/bin | sort | uniq | less
```

## wc: Print Line, Word, and Byte Counts
- The `wc` command is used to display the number of lines, words, and. bytes contained in files.
```zsh
wc ls_output.txt 
# -> 2 3 17 ls_output.txt
```
- In this case, it prints out three numbers; lines, words, and bytes contained in ls_output.txt.
- if executed without command line arguments, `wc` accepts standard input. 
## grep : Print Lines Matching a Pattern
- `grep` is a program used to find text patterns within in files.
```zsh
grep pattern filename
```
- When `grep` encounters a "pattern" in the file, it prints out the lines containing it.
- There are a couple of handy options for `grep`
	- -i
		- causes grep to ignore case when performing the search
	- -v
		- tells grep to print only those lines that do not match the pattern. 

## head/tail: Print First/Last part of Files
- The `head` command prints the first 10 lines of a file, and the `tail`command prints the last 10 lines.
```zsh
ls /usr/bin | sort | head -n 5 
```

## tee: Read from Stdin and Output to Stdout and Files
- The `tee` program reads standard input and copies it to both standard output and to one or more files.
- This is useful for capturing a pipeline's contents at an intermediate stage of processing. 
