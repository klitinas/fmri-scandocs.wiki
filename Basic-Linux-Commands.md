Below are some helpful basic Linux command line commands.  
Note: for commands below you can use `man` to find out more info/other options, e.g. `man pwd`   
## Directory Traversing
* `pwd` Lists the current directory you are sitting in
* `ls` Lists the files and directories of the a directory
    * `ls -lrt` An extension of `ls`, lists time stamp, other info of the files
    * `ls P*` Lists all files starting with 'P'
    * `ls *_05500` Lists all ending with '_05500', helpful when looking for a specific exam directory
* `cd <DIR>` change to a different directory
    * `cd /export/subjects` puts you into /export/subjects 
    * `cd ..` moves you up a directory (e.g, if you are in /export/subjects you'll move up to /export/)
* `nautilus` opens a file manager window, similar to a Windows Explorer/Mac Finder interface 

## File Management
* `cat <FILE>` output the contents of a text file (NOTE: works best on shorter files)
* `cp FILE1 FILE2` makes a copy of FILE1 into FILE2
* `mkdir DIR` creates a new directory

  
## Networking
* `ssh user@server` through the terminal window, logs you into a remote computer.  Examples:  
    * `ssh fmrilab@romero` to log into remote computer romero as user=fmrilab  
    *  `ssh fmrilab@141.213.95.83` same as above, but uses romero's IP address instead of the name.  
* `ping <REMOTECOMPUTER>` tries to talk to a remote computer, a good first test to see if networking is behaving.
* `hostname` tells you which computer you are currently on



