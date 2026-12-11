## Mounting and Unmounting Storage Devices
- The first step in managing a storage device is attaching the device to the filesystem tree.
	- This process, called **mounting**, allows the device to interact with the O·S
### Viewing a List of Mounted Filesystems
- The `mount` command is used to mount filesystems, Entering the command without arguments will display a list of the filesystems currently mounted. 
- **output format**
	- `device on mount_point type file_system_type (options)
### Determining Device Names
- Device File
	- Unix 계열 운영체제는 장치를 파일 인터페이스로 추상화하며, 장치 파일은 /dev 디렉터리에 위치한다. 
	- `ls /dev`
	- 현대 운영체제에서는 장치의 연결 및 해제가 동적으로 이루어지므로 장치 이름이 고정되어 있지 않을 수 있다. 

## Creating New Filesystems
- 