- Package management is method of installing and maintaining software on the system. 
- early days of Linux, when one had to download and compile source code to install software.
- but, precompiled package is faster and easier to deal with. 
## Package Systems
- Different distributions use different packaging systems, and as a general rule, a package intended for one distribution is not compatible with another distribution. 
- Most distributions fall into one of two camps of packaging technologies; the Debian .deb camp and the Red Hat .rpm camp. 
## How a Package System Works
- The method of software distribution found in the proprietary software industry usually entails buying a piece of installation media such as an "install disk" or visiting a vendor's website and downloading a product and then running an "installation wizard" to install a new application on the system. 
- Linux doesn't work that way. 
	- Virtually all software for a Linux system will be found on the internet. 
	- Most of it will be provided by the distribution vendor in the form of **package file**, and the rest will be available in source code form that can be installed manually. 
### Package Files
- The basic unit of software in a packaging system is the **package file**. 
- A package file is a compressed collection of files that comprise the software package. 
	- A package may consist of numerous programs and data files that support the programs. 
- In addition to the files to be installed, the package file also includes metadata about the package, such as a text description of the package and its contents. 
- Package files are created by a person known as a **package maintainer**, often an employee of the distribution vendor. 
- 원본 소프트웨어 개발자와 패키지 제작자는 서로 다를 수 있다. 
- 동일한 소프트웨어라도 배포판에 맞춰 다르게 패키징할 수 있다. 
### Repositories
- Packages are made available to the users of a distribution in central repositories that may contain thousands of packages, each specially built and maintained for the distribution. 
- A distribution may contain several different repositories for different stages of the software development life cycle. 
### Dependencies
- Programs are seldom standalone, rather, they rely on the presence of other software components to get their work done. 
- If a package requires a shared resource such as a shared library, it is said to have a dependency. 
### High and Low Level Package Tools 
- Package management systems usually consist of two types of tools. 
	- Low-level tools that handle tasks such as installing and removing package files
	- High-level tools that perform metadata searching and dependency resolution 

## Common Package management Tasks
- Many operations can be performed with the command line package management tools. 
- Also, before any package operations can be performed, the package repository needs to be queried so that the local copy of its database can be synchronized.
	- Red Hat's dnf program does this automatically and updates the local database if too much time has elapsed since the last update. 
	- Debian's apt program must be with the update command to explicitly update the local database.
### Finding a Package in a Repository 
- Using the high-level tools to search repository metadata, a package can be located based on its name or description 
	- Debian 
		- ```bash
		  $ apt update
		  $ apt search search_string
		  ```
	- Red Hat
		- `dnf search search_string`

### Installing a Package from a Repository 
- High-level tools permit a package to be downloaded from a repository and installed with full dependency resolution. 
	- Debian
		- `apt update; apt install package_name`
	- Red Hat
		- `dnf install package_name`
### Installing a Package from a Package File
- If a package file has been downloaded from a source other than a repository, it can be installed directly using a low-level tool 
	- Debian
		- `dpkg -i package_file`
	- Red Hat
		- `rpm -i package_file`
### Removing a Package
- Packages can be uninstalled using either the high-level or low-level tools. 
	- Debian
		- `apt remove package_name`
	- Red Hat
		- `apt erase package_name`
### Updating Packages from a Repository
- The most common package management task is keeping the system up-to-date with the latest version of packages. 
	- Debian
		- `apt update; apt upgrade`
	- Red Hat
		- `dnf update`
### Upgrading a Package from a package File 
- if an updated version of a package has been downloaded from a non-repository source, it can be installed, replacing the previous version
	- Debian
		- `dpkg -i package_file`
	- Red Hat
		- `rpm -U package_file`
### Listing Installed Packages
- Lists the commands we can use to display a list of all the packages installed on the system
	- Debian
		- `dpkg -i`
	- Red Hat
		- `rpm -qa`
### Determining Whether a Package is Installed
- Lists the low-level tools we can use to display whether a specified package is installed.
	- Debian
		- `dpkg -s package_name`
	- Red Hat
		- `rpm -q package_name`
### Displaying information About on Installed Package
- If the name of an installed package is known, we can use the commands to display a description of the package
	- Debian
		- `apt show package_name`
	- Red Hat
		- `rpm info package_name`
### Finding Which Package Installed a File 
- To determine what package is responsible for the installation of a particular file
	- Debian
		- `dpkg -S file_name`
	- Red Hat 
		- `rpm -qf file_name`
- 