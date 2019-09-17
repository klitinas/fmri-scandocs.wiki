Data from the outside scanner will be transferred to toro.  Inside will transfer to epyc    
## Preparation
1.  Clear off disk space on the scanner.  Open a terminal to remove old files:  
`cs`  
which is a shortcut to the 'cleanscanner' command.  NOTE:  execute this on the scanner, not the server.
2.  Log into the server by typing `ssh username@[SERVERNAME]`.  For techs: username is `fmritech`. Inside server is `epyc`, outside is `toro`.  
3.  Execute the command `neton` and enter your password as prompted.  This will enable the network needed to transfer files to the server.

## Scanning
### Functional/DTI
1.  Scan each series
2.  After a series is complete, scripts will automatically run to transfer data to the server.  A dialog box will pop up after a few moments showing where files have been copied to (should be `/export/subjects/scratch/[SUBJECT]_[EXAM]/`) and the list of what has been transferred.  You should expect to see the following:
    * For SPIRAL, pfile [`P#####.7`] or for EPI, a series of dicoms [`s#####`]
    * 4 physio files, if applicable.  They will start with `PPG` or `RESP`.  
  
### Others [structural, spectroscopy, etc.]  
1. Scan these series as usual, that data will be transferred at the end of the exam.
## Post-Scanning
1. After the exam is done, open a terminal window.
2. Log into the server by typing `ssh username@[SERVER]`.  Full time techs:  username is your uniqname.  Others: username is `fmritech`.
3. Transfer over structural dicom files as well as any spectroscopy pfiles/dicoms collected, execute  
`fetchexam EXAMNUM`  
4.  Still on the server, run a script to get a summary of files that were transferred.  Look for any discrepancies between what is listed and what was collected.  Execute
`checkexam EXAMNUM`  
5. On scanner, transfer multiband raw data to the server: `mbpush [EXAMNUM]` or `multibandpush [EXAMNUM]`

6. On the server, change into the subject directory just scanned:  
    `cds`  
    `cd [SUBJECT]`  
  
7. [NOTE: almost obsolete] Run the processing stream by typing  
      `um-flex-generic`  
8.  If it shows warnings about unexpected/missing files, make sure it reflects what was collected and type 'y' or 'n' accordingly.
9.  Still on the server, execute the `netoff` command to disable the network connection that was activated via `neton`.
  
