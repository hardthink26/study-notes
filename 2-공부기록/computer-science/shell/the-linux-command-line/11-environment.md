- environment
	- The shell maintain a body of information during our shell session 
	- Programs stored in the environment to determine facts about the system's configuration. 
## What is Stored in the Environment?
- The shell stores two basic types of data in environment
- They are **environment variables and shell variables**.
	- Shell variables are bits of data placed there by the current instance of bash, and environment variables are everything else. 
	- In addition to variables, the shell stores some programmatic data, namely, aliases and shell functions
### Examining and Environment 
- To see what is stored in the environment, we can use either the set builtin in bash or the printenv program. 
	- The set command will show both the shell and environment variables, while printenv will display only the environment variables. 
## How Is the Environment Established?
- When we log on to the system, the bash program starts and reads a series of configuration scripts called **startup files**, which define the default environment shared by all users. 
	- This is followed by more startup files in our home directory that define our personal environment. 
- The exact sequence depends on the type of shell session being started. There are two kinds.
	- **A login shell session**
		- One in which we are prompted for our username and password. This happens when we log into a graphical environment. 
	- **A non-login shell session**
		- Typically occurs when launching a terminal session in the GUI with our terminal emulator. 
- In addition to reading the startup files, non-login shells inherit the environment variables from their parent process, usually a login shell. 
### What's in a Startup File? 
```bash
# .bash_profile

# Get the aliases and functions
if [ -f ~/.bashrc ]; then
        . ~/.bashrc
fi

# User specific environment and startup programs

PATH=$PATH:$HOME/bin
export PATH
```
- Lines that begin with a # are comments and are not executed by the shell. 
- Next line is **if compound command**
- How the shell knows where to find commands when we enter them on the command line?
	- it searches a list of directories that are contained in the PATH variable. 
- The `export`command tells the shell to make the contents of PATH available to child processes of this shell. 
	- it converts a shell variable into an environment variable. 
### Exploring how Child Processes Inherit Their Environment
- Shell variable are local to the current instance of the shell and are not copied to any children the shell launches. 
- A child process cannot alter the environment of its parent. 
### Launching a Program with a Temporary Environment
- 개념
	- 셀은 특정 프로그램을 실행할 때 임시 환경 변수(Temporary Environment variable)을 전달할 수 있다. 
	- 현재 셀의 환경을 변경하지 않고 특정 프로그램의 실행 환경만 변경할 때 사용한다. 
- 문법 
	- `VARIABLE=value command`
		- 해당 명령어의 실행 환경에 변수를 추가한다. 
		- 기존 환경 변수의 값을 일시적으로 덮어쓸 수 있다. 
		- 명령어가 종료되어도 부모 셀의 환경은 변경되지 않는다. 
## Modifying the Environment
### Which Files Should Modify?
- As a general rule, to add directories to PATH or define additional environment variables, place those changes in .bash_profile(.zprofile)
- For everythin else, place the changes in .bashrc(.zshrc)
### Text Editors
- To edit the shell's startup files, as well as most of the other configuration files on the system, using a program called a **text editor**. 
	- A text editor is a program that is like a word processor in that it allows us to edit the words on the screen with a moving cursor. 
- Text Editors fall into two basic categories; graphical and text-based. 
	- graphical
		- GNOME
			- ship with an editor called gedit, which is usually called "text Editor" in the GNOME menu. 
		- KDE
			- ship with two, which are kwrite and the more advanced kate. 
	- Text-based editors
		- The popular ones we'll often encounter are nano, vi, and emacs
### Using a Text Editor
- Text editors are invoked from the command line by typing the name of the editor followed by the name of the file we want to edit. 
	- If the file does not already exist, the editor will assume that we want to create a new file. 