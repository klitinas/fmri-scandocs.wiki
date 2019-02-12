Below is a summary of Linux commands often used on the fMRI scanners and servers.  
## Scanner
Commands that are run on the scanner, not remotely.
### General
* `cs` shortcut to `cleanscanner`, deletes Pfiles and physio files from `/usr/g/mrraw` and `/usr/g/service/log/gating`  
* `mbpush [EXAMNUM]` or `multibandpush [EXAMNUM]`, transfers multiband raw data to the server 

* `ssh user@servername` through the terminal window, logs you into a remote computer.  Used most often to log into our servers from the scanner console.  Notes:
    * Full-time techs will log in to the servers using their **uniqname** as the remote user.  Part-time techs will login as **fmritech**.  The exception to this is when logging on to cameron which only uses the fmrilab account.  

    * Inside scanner:  Servers are **romero** (regular studies) or **cameron** (studies running multiband). Usage:  
        * `ssh fmritech@romero` logs onto romero as user=fmritech  
        * `ssh fmrilab@cameron` logs onto cameron as user=fmrilab 
    * Outside scanner:  Server is **toro** for all studies. Usage:  
        * `ssh fmritech@toro` logs onto toro as user=fmritech  

### Inside scanner
* `pushexam <EXAMNUM>` used for multiband studies done inside, pushes structural data to cameron at the end of the exam
 
  
  
## Servers
Commands run on the remote servers (need to ssh into them first)
### General
* `cds` shortcut, changes directory to `/export/subjects/scratch/` where data is autotransferred.
### Inside scanner
#### Romero
* `fetchexam <EXAMNUM>` run on romero for non-multiband studies, fetches structural data to romero at the end of the exam
* `um-flex` run on romero at the end of the study after fetching the structural data over, starts the processing of non-multiband studies.  
#### Cameron
* `scan` starts the program that transfers multiband data to the server.   

### Outside scanner
The server to use for all outside scanning is **toro**.
* `neton` before the scan starts, enables the needed network connection.  Will require the user password
* `netoff` execute after the scan has ended. Disables the network connection enabled via neton.  Will require the user password
* `scan` starts the program that transfers multiband data to the server. If neton has not been called previously, this will prompt for a password to enable the network before starting to stream data.
* `fetchexam <EXAMNUM>` run on toro for all studies, fetches structural data to toro at the end of the exam




 


