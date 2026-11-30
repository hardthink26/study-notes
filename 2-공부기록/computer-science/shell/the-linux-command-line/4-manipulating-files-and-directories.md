### main command line 
- `cp`
	- Copt files & directories 
- `mv`
	- Move/rename files and directories 
- `mkdir`
	- Create directories 
- `rm`
	- Remove files & directories 
- `ln`
	- Create Hard & symbolic links 

### 왜 쓸까? 
- complicated tasks can be easier with the command line programs. 

### Wildcards 
- it provides special characters to help you specify groups of filenames 
- These special characters are called **wildcards(which is known as globbing)**
	- \* : Matches any characters
	- ? : Matches any single character
	- [characters] : Matches any character that is a member of the set characters
	- [!characters] : Matches any character that is not a member of the set characters
	- \[[:class:]]: Matches any character that is a member of the specified class 
- **wildcard Examples**
	- \* : All files
	- g\* : Any file beginning with g
	- b\*.txt: Any file beginning with b followed by any characters and ending with .txt
	- Data???: Any file beginning with Data followed by exactly three characters
	- [abc]\* : Any file beginning with either an *a*, a *b*, or a *c* 
	- BACKUP.\[0-9\]\[0-9\]\[0-9\] : Any file beginning with BACKUP. followed by exactly three numerals
	- \[\[:upper:\]\]: Any file beginning with an uppercase letter
	- \[!\[:digit:\]\]: Any file not beginning with a numeral 
	- \*\[\[:lower:\]123\]: Any file ending with a lowercase letter or the numerals 1, 2, or 3
### mkdir - Create Directories 
- the mkdir command is used to create directories. 
- `mkdir directory...`:
	- when three periods follow an argument in the description of a command, it means that the argument can be repeated. 
### cp - Copy Files & Directories
- the `cp` command copies files or directories. 
	- `cp item1 item2`
		- copies the single file or directory item1 to the file or directory item2 
	- `cp item... directory`
		- copies multiple items(either files or directories) into a directory 
### mv - Move & Rename Files 
- the `mv` command performs both file moving & file renaming, depending on how it is used.
	- `mv item1 item2`
		- to move or rename the file or directory item1 to item2. 
	- `mv item... directory`
		- to move one or more items from one directory to another. 
### rm - Remove Files & Directories
- The `rm` command is used to remove files & directories
	- `rm item...`
		- where item is one or more files or directories. 
- **주의사항**
	- rm 과 와일드카드를 같이 쓸 때는 먼저 `ls`로 뭐가 있는지 확인!!! 
### ln - Create link 
- The `ln` command is used to create either hard or symbolic links.
	- `ln file link`
		- create a hard link 
	- `ln -s item link`
		- create a symbolic link 
- **hard link**
	- Hard links are the original Unix way of creating links, compared to symbolic links
	- By default, every file has a single hard link that gives the file its name. 
	- create an additional directory entry for a file. 
	- **two limitaations**
		- A hard link can't reference a file outside its own file system.
		- A hard link may not reference a directory 
- **soft link**
	- Symbolic linkw were created to overcome the limitations of hard links.
	- they work by creating a special type of file that contains a text pointer to the referenced file of directory. 
		- A file pointed to by a symbolic link and the symbolic link itself are largely indistinguishable from one another. 
		- when deleting a symbolic link, only the link is deleted, not the file itself.
		- if the file is deleted before the symbolic link, the link will continue to exist but will point to nothing.
			- the link is said to **broken**. 