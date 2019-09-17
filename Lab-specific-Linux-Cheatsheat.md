Below is a summary of Linux commands often used on the fMRI scanners and servers.  
## Scanner
Commands that are run on the scanner, not remotely.
### General
* `cs` shortcut to `cleanscanner`, deletes Pfiles and physio files from `/usr/g/mrraw` and `/usr/g/service/log/gating`  
* `mbpush [EXAMNUM]` or `multibandpush [EXAMNUM]`, transfers multiband raw data to the server 

* `ssh user@servername` through the terminal window, logs you into a remote computer.  Used most often to log into our servers from the scanner console.  Notes:
    * Full-time techs will log in to the servers using their **uniqname** as the remote user.  All techs will login as **fmritech**.    

    * Inside scanner:  Server is **epyc** for all studies. Usage:  
        * `ssh fmritech@epyc` logs onto epyc as user=fmritech  
        * `epyc`:  shortcut to do the same as above.
    * Outside scanner:  Server is **toro** for all studies. Usage:  
        * `ssh fmritech@toro` logs onto toro as user=fmritech  



### Outside scanner
* `dcm2fiona <EXAMNUM>` transfers dicom data to the fiona box (ABCD studies only)
 
  
  
## Servers
Commands run on the remote servers (need to ssh into them first)
### General
* `cds` shortcut, changes directory to `/export/subjects/scratch/` where data is autotransferred.
* `scan_stab` starts the 32 channel stability (epyc or toro)
* `fetchexam <EXAMNUM>` run on servers for non-multiband studies, fetches structural data from scanner at the end of the exam
* `checkexam <EXAMNUM>` run on servers for non-multiband studies, gives summary of what has been transferred to server
### Inside scanner
#### epyc

* `um-flex` run on epyc at the end of the study after fetching the structural data over, starts the processing of older non-multiband studies (NOTE: soon to be obsolete).  
   

The server to use for all outside scanning is **toro**.
* `neton` before the scan starts, enables the needed network connection.  Will require the user password
* `netoff` execute after the scan has ended. Disables the network connection enabled via neton.  Will require the user password




 


