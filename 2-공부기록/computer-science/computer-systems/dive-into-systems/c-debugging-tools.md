- two debugging tools
	- GNU debugger(GDB): which is useful for examining a program's runtime state
	- Valgrind: a code profiling suite. 
## Debugging with GDB
- GDB can help programmers find and fix bugs in their programs. 
- A debugger is a program that controls the execution of another program
- GDB users typically set breakpoints in their programs. 

### Getting Started with GDB
- When debugging a program, it helps to compile it with the -g option, which adds extra debugging information to the binary executable file. 
- When compiling for debugging, avoid compiler optimizations
	- Compiler optimized code is often very difficult to debug because sequence of optimized machine code often don't clearly map back to C source code. 