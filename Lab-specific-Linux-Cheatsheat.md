Below is a summary of Linux commands often used on the fMRI scanners and servers.  
## Scanner
* `cs` shortcut to `cleanscanner`, deletes Pfiles and physio files from `/usr/g/mrraw` and `/usr/g/service/log/gating`  

* `ssh user@servername` through the terminal window, logs you into a remote computer.  Used most often to log into our servers from the scanner console.  Notes:
    * Full-time techs will log in to the servers using their **uniqname** as the remote user.  Part-time techs will login as **fmritech**.  The exception to this is when logging on to cameron which only uses the fmrilab account.  

    * Inside scanner:  Servers are **romero** (regular studies) or **cameron** (studies running multiband). Usage:  
        * `ssh fmritech@romero` logs onto romero as user=fmritech  
        * `ssh fmrilab@cameron` logs onto cameron as user=fmrilab 
    * Outside scanner:  Server is **toro** for all studies. Usage:  
        * `ssh fmritech@toro` logs onto toro as user=fmritech 


