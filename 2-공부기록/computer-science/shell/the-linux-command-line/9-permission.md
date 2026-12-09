- The computer would support many users at the same time. 
- To make this practical, a method had to be devised to protect the users from each other. 
	- After all, the actions of one user could not be allowed to crash the computer, nor could one user interfere with the files belonging to another user. 
## Owners, Group Members, and Everybody Else
- In the Unix security model, a user may own files and directories.
- when a user owns a file of directory, the user has control over its access. 
- Users can belong to a group consisting of one or more users who are given access to files and directories by their owners. 
- An owner may also grant some set of access rights to everybody , which in Unix terms is referred to as the **world**. 
```bash 
$ id #bash 
# -> uid=1000(me) gid=1000(me)
```
```zsh
$ id #zsh
#-> uid=501, gid=20(staff)
```

* **Linux (UPG: User Private Group 방식)**
  * 계정 생성 시 **사용자 이름과 동일한 개인 전용 그룹**을 자동 생성
  * `uid`와 `gid`가 동일한 번호로 할당됨 (예: `uid=500`, `gid=500`)
  * *목적*: 사용자별 독립 그룹을 부여해 다른 사용자와의 파일 권한 간섭 방지

* **macOS / 전통 Unix (Common Group 방식)**
  * 개인 전용 그룹을 따로 만들지 않고 **공통 기본 그룹**에 일괄 할당
  * `uid`와 `gid`가 다르게 표시됨 (예: `uid=501`, `gid=20(staff)`)
  * *실습 시 차이*: 파일 생성(`touch`) 후 `ls -l` 확인 시 `소유자:그룹`이 `내계정:staff` 형태로 출력됨
## Reading, Writing, and Executing
- Access rights to files and directories are defined in terms of read access, write access, and execution access. 
```zsh
ls -l foo.txt
-rw-rw-r-- 1 me    me   0 2018-03-06 14:52 foo.txt
```
- The first 10 characters of the listing are the **file attributes**. 
	- The first of these characters is the **file type**. 
		- **-** : A regular file 
		- **d**: A directory 
		- **l**: A symbolic link
		- **c**: A character special file
			- This file type refers to a device that handles data as a stream of bytes. 
		- **b**: A block special file.
			- This file type refers to a device that handles data in blocks. 
- The remaining nine characters of the file attributes, called the **file mode**, represent the read, write, and execute permissions for the file's owner, the file's group onwer, and everybody else. 
	- **permission Attributes**
		- r 
			- (in file): Allows a file to open and read.
			- (in dir): Allows a directory's content to be listed if the execute attribute is also set. 
		- w
			- (in file): Allows a file to be written to or truncated
				- however, this attribute does not allow files to be renamed or deleted. 
			- (in dir): Allows files within a directory to be created, deleted, and renamed if the execute attribute is also set. 
		- x
			- (in file): Allows a file to be treated as a program and executed. 
			- (in dir): Allows a dir to be entered.
### chmod: Change File Mode
- To change the mode(permissions) of a file or directory, use the `chmod` command. 
- Be aware that only the file's owner or the superuser can change the mode of a file or directory. 
- `chmod` supports 2 distinct ways of specifying mode changes. 
	- Octal number representation
		- Octal(base 8) is numbersystems often used to express numbers on computers. 
			- Octal(0) -> Binary(000) -> File mode(---)
			- Octal(1) -> Binary(001) -> File mode(--x)
			- ..
			- Octal(7) -> Binary(111) -> File mode(rwx)
		- `chmod 600 foo.txt`
			- By passing the argument 600, we were able to set the permissions of the owner to read & write while removing all permissions from the group owner and world. 
		- 주요 숫자들
			- 7(rwx), 6(rw-), 5(r-x),4(r--),...0(---)
	- Symbolic representation 
		- chmod supports a symbolic notation for specifying file modes, Symbolic notation is divided into three parts.
			- Who the change will affect
			- Which operation will be performed
			- What permission will be set 
		- To specify who is affected, a combination of the characters u, g, o, and a is used.
			- u : Short for "user" but means the file or directory owner.
			- g: Group owner
			- o : Short for "others" but means world. 
			- a : Short for "all". This is a combination of u, g, and o. 
				- If no character is specified, "all" will be assumed. 
				- the operation +: a permission is to be added
				- the operation - : a permission is to be taken away
				- the operation =: only the specified permissions are to be applied and that all others are to be removed. 
				- ex)
					- u+x: Add execute permission for the owner
					- +x: Add execute permission for the owner, group, and world.This is equivalent to a+x
					- o-rw: Remove the read and write permissions from anyone besides the owner and group owner. 
			- Symbolic notation does offer the advantage of allowing you to set a single attribute without disturbing any of the others. 
- **umask-Set Default Permissions**
	- The `umask`command controls the default permissions given to a file when it is created. 
- **some special Permissions**
	- It is more technically correct to express it in four digits. Because, in addition to read, write, and execute permissions, there are some other, less used, permissions settings. 
		- setuid bit(octal 4000)
			- when applied to an executable file, it changes the effective user ID from that of the real user to that of the program's owner. 
			- Because this raises security concerns, the number of setuid programs must be held to an absolute minimum. 
		- setgid bit(octal 2000)
			- change the effective group ID from the real group ID of the real user to that of the file owner. 
		- sticky bit(octal 1000)
			- This is a holdover from ancient Unix. where it was possible to mark an executable file as "not swappable" 
## Changing identities
- There are three ways to take on an alternate identity.
	- Log out and log back in as the alternate user
	- Use the `su` command
	- Use the `sudo` command 
- `su`command allows you to assume the identity of another use and either start a new shell session with that user's iD or issue a single command as that user. 
- `sudo`command allows an administrator to set up a configuration file called /etc/sudoers and define specific commands that particular users are permitted to execute under an assumed identity. 
### su: Run a Shell with Substitue user and Group IDs
- `su [-[l]] [user]` 
	- if the -l option is included, the resulting shell session is a login shell for the specified user. 
	- This means the user's environment is loaded and the working directory is changed to the user's home directory. 
### sudo: Execute a Command As Another User
- The `sudo` command is like `su` in many ways but has some important additional capabilities. 
	- The administrator can configure `sudo`to allow an ordinary user to execute commands as a different user in a controlled way. 
	- The use of `sudo` does not require access to the superuser's password. 
### chown: Change File Owner and Group
- The `chown` command is used to change the owner and group owner of a file or directory. 
- Superuser privileges are required to use this command.
	- `chown [owner][:[group]] file...`
		- chown can change the file owner and/or the file group owner depending on the first argument of the command. 
	- **argument**
		- bob
			- Changes the ownership of the file from its current owner to user bob.
		- bob:users
			- Changes the ownership of the file from its current owner to user bob and changes the file group owner to group users.
		- :admins
			- Changes the group owner to the group admins. The file owner is unchanged.
		- bob:
			- Changes the file owner from the current owner to user bob and changes the group owner to the login group of user bob. 
### chgrp: Change Group Ownership 
- In Older versions of Unix, the `chown` command changed only file ownership, not group ownership. 
- For that purpose, a separate command, `chgrp`, was used. 

## Changing Your Password
- To set of change a password, use the `passwd` command. 
	- `passwd [user]`
- If you have superuser privileges, you can specify a username as an argument to the `passwd`command to set the password for another user. 


