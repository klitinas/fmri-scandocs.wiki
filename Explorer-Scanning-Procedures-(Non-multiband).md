Conventional spiral/EPI non-multiband studies do not need to be streamed as the study is progressing.  Data will be transferred to romero.    
## Preparation
1.  Clear off disk space on the scanner at the start of the day.  Open a terminal to remove old files:  
`cs`  
which is a shortcut to the 'cleanscanner' command.  NOTE:  execute this on the scanner, not the server.

## Scanning
### Functional/DTI
1.  Scan each series
2.  After a series is complete, scripts will automatically run to transfer data to romero.  A dialog box will pop up after a few moments showing where files have been copied to (should be `/export/subjects/scratch/[SUBJECT]_[EXAM]/`) and the list of what has been transferred.  You should expect to see the following:
    * For SPIRAL, pfile [`P#####.7`] or for EPI, a series of dicoms [`s#####`]
    * 4 physio files, if applicable.  They will start with `PPG` or `RESP`.  
  
### Others [structural, spectroscopy, etc.]  
1. Scan these series as usual, that data will be transferred at the end of the exam.
## Post-Scanning
1. After the exam is done, open a terminal window.
2. Log into romero by typing `ssh username@romero`.  Full time techs:  username is your uniqname.  Others: username is `fmritech`.
3. Transfer over structural dicom files as well as any spectroscopy pfiles/dicoms collected, execute  
`fetchexam EXAMNUM`  
4. On romero, change into the subject directory just scanned:  
    `cds`  
    `cd [SUBJECT]`  
  
5. Run the processing stream by typing  
      `um-flex`  
6.  If it shows warnings about unexpected/missing files, make sure it reflects what was collected and type 'y' or 'n' accordingly.
  
