- goals of the command line 
	- doing the most work with the fewest number of keystrokes.
	- never having to lift your fingers from the keyboard and reach for the mouse. 
## Command Line Editing
- bash uses a library called **Readline** to implement command line editing. 
### Cursor Movement Commands
- ctrl + A : Move cursor to the beginning of the line 
- ctrl + E : Move cursor to the end of the line 
- ctrl + F: Move cursor forward one character
- ctrl + B: Move cursor backward one character
- option + F: Move cursor forward one word
- option + B: Move cursor backward one word. 
- ctrl + L : Clear the screen and move the cursor to the top left corner. the `clear` command does the same thing. 
### Modifying Text
- ctrl + D : Delete the character at the cursor location
- ctrl + T : Transpose the character at the cursor location with the one preceding it. 
- option + T: Transpose the word at the cursor location with the one preceding it. 
- option + L: Convert the characters from the cursor location to the end of the word to lowercase.
- option + U: Convert the characters from the cursor location to the end of the word to uppercase. 
### Cut and Paste Commands 
- ctrl + K : Kill text from the cursor location to the end of line. 
- ctrl + U: kill text from the cursor location to the beginning of the line.(**in linux**)
- option + D: kill text from the cursor location to the end of the current word
- option + delete: Kill text from the cursor location to the beginning of the current word.if the cursor is at the beginning of a word, kill the previous word. 
- ctrl+ Y: Yank text from the kill-ring and insert it at the cursor location. 
## completion
- completion occurs when you press the TAB key while typing a command
## Using history
- The list of commands ks kept in home directory in a file called **bash_history**
### Searching History
- At any time, we can view the contents of the command history list 
- `$ history | less`
- another approach 
	- ctrl + R 
		- This means we can tell bash/zsh to search the history list as we enter characters
		- When you find it, you can either press ENTER to execute the command or press `CTRL+J` to copy the line from the history list to the current command line. 
### History expansion 
- The shell offers a specialized type of expansion for items in the history list by using the ! character. 
	- !!: Repeat the last command. It is probably easier to press the up arrow and ENTER
	- !number: Repeat history list item number
	- !string: Repeat last history list item starting with string
	- !?string: Repeat last history list item containing string. 