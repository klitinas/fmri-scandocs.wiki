Most multiband studies on the inside scanner stream data to cameron.  
## Preparation
1. In the back room connect the red ethernet cable to the correct network port of cameron.  This will allow data to be transferred to the server as the scan is running.![](https://github.com/klitinas/fmri-scandocs/blob/master/cameron_10net.png)


2. Open a terminal on the scanner and log into cameron as user=fmrilab by typing: 
    
    `ssh fmrilab@cameron`  

## Scanning
### Multiband Functional
 1. In the terminal window that is connected to cameron, start service that will start the data streaming by typing  
  
    `scan`  
 2. Make sure that it displays the message that the program is waiting for Scan Prep.  If it aborts after complaining about network problems, make sure that the red ethernet cable in the back room is correctly connected to cameron and the port is flashing red.  
 3. Once the series starts check the terminal window that the data is being streamed (should display several messages per second)
 4. After the series is complete the data will be stored on cameron in `/export/subjects/[SUBJECT]_[EXAM]/func/[TASK]/run_##/`

### Multiband DTI Fieldmap
1. Collect the DTI field map, no need to stream to the server
2. Series data will be stored on cameron in  `/export/subjects/[SUBJECT]_[EXAM]/dti/fieldmap/`, look for a .tgz that is ~538MB in size.  

### Multiband DTI
 1. In the terminal window that is connected to cameron, start service that will start the data streaming by typing  
  
    `scan`  
 2. Make sure that it displays the message that the program is waiting for Scan Prep.  If it aborts after complaining about network problems, make sure that the red ethernet cable in the back room is correctly connected to cameron and the port is flashing red.  
 3. Once the series starts check the terminal window that the data is being streamed (should display several messages per second)
 4. After the series is complete the data will be stored on cameron in `/export/subjects/[SUBJECT]_[EXAM]/dti/[SERIESNAME]/run_##/`
### Others [structural, spectroscopy, etc.]  
1. Scan these series as usual, that data will be transferred at the end of the exam.
## Post-Scanning
1. After the exam is done, go to a terminal window.  To transfer over structural dicom files as well as any spectroscopy pfiles/dicoms collected, execute
  
`pushexam_cameron [EXAMNUM]`  
  
  
2. [not in place yet], eventually some file checker for the exam