- Modern operating systems are usually **multitasking**, meaning they create the illusion of doing more than one thing at once by repidly switching from one executing program to another. 
- The kernel manages this through the use of **processes**. 
	- Processes are how Linux organizes the different programs waiting for their turn at the CPU. 
## How a process work
1. When a system starts up, the kernel initiates a few of its own activies as processes and launches a program called **init.** 
2. init runs a series of shell scripts called **init scripts**, which start all the system services. 
	- Many of these services are implemented as **daemon programs**, programs that just sit in the background and do their thing without having any user interface. 
- The fact that a program can launch other program is expressed in the process scheme as a parent process producing a **child process**. 
	- The kernel maintains information about each process to help keep things organized. 
	- example)
		- each process is assigned a number called a process ID(PID).
			- PIDs are assigned in ascending order, with **init** always getting PID 1. 
			- The kernel also keeps track of the memory assigned to each process, as well as processes' readiness to resume execution. 
		- Like files, processes also have owners and user IDs, effectice user IDs... 
## Viewing processes
- The most commly used command to view processes is `ps`
```zsh
$ ps 
PID TTY TIME CMD
5198 ttys003 00:00:00 -zsh
```
- TTY(teletype)
	- refer to the controlling terminal for the process
	- Unix show its age 
- TIME
	- the amount of CPU time consumed by the process. 
- Because the system is running a lot of processes, `ps` produces a long lists. 
	- It is often to pipe the output from `ps` into `less`for easier viewing. 
## Viewing Processes Dynamically with top
- To see a more dynamic view of the machine's activity, we use the `top` command. 
- The `top`program displays a continuously updating display of the system processes listed in order of process activity. 
- The `top` display consists of two parts: a system summary at the top of the display, followed by a table of processes sorted by CPU Activity. 
## Controlling Processes
```zsh 
$ sleep 60 
```
- After entering the command, process is running. 
### Interrupting a Process 
- Press CTRL + C
	- That command interrupts a program. 
		- This means we are politely asking the program to terminate. 
### Putting a Process in the Background 
- We can do this by placing the program in the background. 
- Think of the terminal as having a **foreground** and a **background(with stuff hidden behind the screen)**. 
```zsh
$ sleep 60 &
[1] 22343
```
- After entering the command, the numbers are came out. 
	- This message is part of a shell feature called **job control**. 
		- With this message, the shell is telling us that we have started job number 1([1]) and that it has PID 22343. 
- The shell's job control facility also gives us a way to list the jobs that have been launched from our terminal. 
```zsh
% jobs
[1] + running sleep 60
```
### Returning a Process to the Foreground 
- To return a process to the foreground, use the `fg` command 

```zsh
$ fg %1 
sleep 60 
```
- The `fg`command followed by a percent sign and job number(called a **jobspec**)

### Stopping(pausing) a Process
- This is often done to allow a foreground process to be moved to the background. 
- To stop a foreground process and place it in the background, press CTRL+Z 
- also, continux the program's execution in the foreground, using the `fg`command or resume the program's execution in the background with the `bg` command 

## So, why launch a graphical program from the command line? 
- The Program you want to run might not be listed on the window manager's menus
- By launching a program from the command line, you might be able to see error messages that would otherwise be invisible if the program were launched graphically. 
## Signals
- The `kill` command is used to kill processes. 
- This allows us to terminate programs that need killing. 
```zsh
$ sleep 60 &
[1] 57333
$ kill 57333
[1] + terminated sleep 60 
```
- use the `kill` command and specify the PID of the process we want to terminate. 
	- also, specified the process using a jobspec(for ex, %1) instead of PID. 
### kill command (more in details)
- The kill command doesn't exactly "kill" processes; rather, it send them **signals**
- Signals are one of several ways that the O·S communicates with programs. 
	- In the case of CTRL + C 
		- a signal called **INT(interrupt)** is sent
	- CTRL + Z
		- a signal called **TSTP(terminal stop)** is sent. 
- programs "listen" for signals and may act upon them as they are received. 
### Sending Signals to Processes with kill 
- The `kill` command is used to send signals to programs.
- `kill -signal PID...`
	- if no signal is specified on the command line, then the `TERM(terminate)`signal is sent by default. 
- the `kill`command is most often used to send the signals with signals
	- Number:1 / HUP 
		- Hang up, Ths signal is used to indicate to programs that the controlling terminal has "hung up". 
		- The effect of this signal can be demonstrated by closing a terminal session. 
		- This signal is also used by many daemon programs to cause a reinitialization. 
	- 2/ INT 
		- Interrupt, This performs the same function as CTRL-C sent from the terminal. 
		- It will usually terminate a program. 
	- 9/ KILL
		- Whereas programs may choose to handle signals sent to them in different ways, including ignoring them all together. 
		- The `KILL`signal is never actually sent to the target program. 
			- Rather, the kernel immediately terminates the process. 
	- 15/ TERM
		- terminate, This is the default signal sent by the `kill`command. 
	- 18/CONT
		- Continue, This will restore a process after a `STOP`or `TSTP`signal. 
	- 19/STOP
		- This signal causes a process to pause without terminating. 
	- 20/TSTP
		- Terminal Stop, This is the signal sent by the terminal when CTRL+Z is pressed. 
		- Unlike the `STOP`signal, the `TSTP`signal is received by the program, but the program may choose to ignore it. 
- **Other common signal**
	- 3/ QUIT
		- Quit. 
	- 11/ SEGV
		- SEgmentation violation. This signal is sent if a program makes illegal use of memory. 
	- 28/ WINCH
		- Window change, This is the signal sent by the system when a window changes size. 
### Sending Signals to Multiple Processes with killall 
- `killall [-u user] [-signal] name...`
	- as with `kill`, must have superuser privileges to send signals to processes that don't belong to you. 
## Shutting Down the System 
- The process of shutting down the system involves the orderly termination of all the processes on the system, as well as performing some vital housekeeping chores before the system powers off. 
```zsh
$ sudo reboot
```
```zsh
$ sudo shutdown -h now
```
- this command provide a time delay to the shutdown event. 

- Once the `shutdown`command is executed, a message is "broadcast"to all logged-in users warning them of the impending event. 

## More Process-Related Commands
- The monitoring processes is an important system administration task
- `pstree`
	- Outputs a process list arranged in a tree-like pattern showing the parent-child relationships between processes
- `vmstat`
	- Outputs a snapshot of system resource usage including memory, swap, and disk I/O.