All data from multiband studies outside will be transferred to toro.    
## Preparation
1.  Clear off disk space on the scanner.  Open a terminal to remove old files:  
`cs`  
which is a shortcut to the 'cleanscanner' command.  NOTE:  execute this on the scanner, not the server.
2.  Log into toro by typing `ssh username@toro`.  Full time techs:  username is your uniqname.  Others: username is `fmritech`.
3.  Execute the command `neton` and enter your password as prompted.  This will enable the network needed to transfer files to the server.

## Scanning
### Multiband Functional
 1. In the terminal window that is connected to toro, start service that will start the data streaming by typing  
  
    `scan`  
 2. Make sure that it displays the message that the program is waiting for Scan Prep.  Enter a password if prompted (generally comes up if `neton` was not executed previously).
 3. Once the series starts check the terminal window that the data is being streamed (should display several messages per second)
 4. After the series is complete the data will be stored on toro in `/export/subjects/scratch/[SUBJECT]_[EXAM]/func/[TASK]/run_##/`

### Multiband DTI Fieldmap
1. Collect the DTI field map, no need to stream to the server
2. Series data will be stored on toro in  `/export/subjects/[SUBJECT]_[EXAM]/dti/fieldmap/`, look for a .tgz that is ~538MB in size.  

### Multiband DTI
 1. In the terminal window that is connected to toro, start service that will start the data streaming by typing  
  
    `scan`  
 2. Make sure that it displays the message that the program is waiting for Scan Prep.  Enter a password if prompted (generally comes up if `neton` was not executed previously).
 3. Once the series starts check the terminal window that the data is being streamed (should display several messages per second)
 4. After the series is complete the data will be stored on toro in `/export/subjects/scratch/[SUBJECT]_[EXAM]/dti/[SERIESNAME]/run_##/`
### Others [structural, spectroscopy, etc.]  
1. Scan these series as usual, that data will be transferred at the end of the exam.

## Post-Scanning
1. After the exam is done, open a terminal window.
2. Log into toro by typing `ssh username@toro`.  Full time techs:  username is your uniqname.  Others: username is `fmritech`.
3. Transfer over structural dicom files as well as any spectroscopy pfiles/dicoms collected, execute  
`fetchexam EXAMNUM`  
4. On romero, change into the subject directory just scanned:  
    `cds`  
    `cd [SUBJECT]`  
  
5.  Still on toro, execute the `netoff` command to disable the network connection that was activated via `neton`.




