# Before going to code section to see the commands, below is prerequisites and fundamentals to start practising the Linux commands.

### Linux Environment
Please ensure you have a Linux environment to start with. If you have no idea, please do one of the below for today's practise.
- If you have Windows machine and don't know how to start, don't worry try either of the below
    - Install [Cygwin](https://www.cygwin.com/) on windows which provides functionalities similar to Linux 
    - Install [Git](https://gitforwindows.org/) on your Windows machine which in turn provides Git Bash which is good to start from.
- If you have Mac book, then open the Terminal window
- It will be great if you already have access to Linux box (use Putty or your favourite terminal emulator like MobaXterm or Keaterm) or using a Linux OS like Ubuntu or Fedora. 
- If you have access to cloud, open your linux terminal using the CLI. 

### Linux shell
Shell is nothing but the Command Line Interpreter (CLI) for human users to communicate to the  Linux Kernal. The Shell in Linux is nothing but the cmd (Command Prompt) or cmd.exe in Windows. There are multiple types of Shell available and the most preferred is Bourne Again shell (bash) which is more user-friendly than C shell (csh), Bourne shell (sh), Korn shell (ksh) and POSIX shell (sh).

### Linux Kernal
The [Linux kernel](https://www.redhat.com/en/topics/linux/what-is-linux) is the main component of a Linux operating system (OS) and is the core interface between a computer’s hardware and its processes. Linux Kernal is the piece of software that Linus Torvalds contributed as open source and now being used in multiple operating systems including android OS. In nutshell, the Linux Kernal is the interface between user and the hardware controlling the memory, CPU, device drivers and all processes initiated based on the user and application events.

### Basic commands and usage

- ls - list files and directories on the current path (similar to 'dir' command in Windows cmd) 
- pwd - show the present(/print) working directory
- clear - clears the screen (similar to 'clr' command in Windows cmd)
- cd - change directory
- man <command> - shows the man page of command. very useful to understand the command purpose and usage. Try "man ls". The usage is "man \<command-name\>".
- mkdir <directory-name> - make a new directory in the current directory
- rmdir <empty-directory> - command to delete empty directory
- rmdir -rf <dir-with-contents> - command to delete directory and sub-directories
- cp \<file/fully-qualifies-path up on file in different directory\> \<destination dir path\>

Watch [this YouTube video](https://youtu.be/IVquJh3DXUA) which is very essential in learning the usage of the above said Linux fundamental commands.

Check [the code for day-1](https://github.com/PrabhasRepo2020/AtoZ-Linux/blob/main/day-001.sh) which shall be downloaded as zip or cloned from repo. 
