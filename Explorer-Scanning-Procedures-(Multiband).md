Most multiband studies on the inside scanner stream data to cameron.  
## Preparation
* In the back room connect the red ethernet cable to the correct network port of cameron [pic].  This will allow data to be transferred to the server as the scan is running.
* Open a terminal on the scanner and log into cameron as user=fmrilab by typing: 
    
    `ssh fmrilab@cameron`  

## Scanning
### Multiband Functional
 1. In the terminal window that is connected to cameron, start service that will start the data streaming by typing  
  
    `scan`  
 2. Make sure that it displays the message that the program is waiting for Scan Prep.  If it aborts after complaining about network problems, make sure that the red ethernet cable in the back room is correctly connected to cameron and the port is flashing red.  
 3. Once the series starts check the terminal window that the data is being streamed (should display several messages per second)
 4. After the series is complete the data will be stored on cameron in `/export/subjects/[SUBJECT]_[EXAM]/func/[TASK]/run_##/`

### Multiband DTI Fieldmap
### Multiband DTI
### Others  
* Scan these series as usual
## Post-Scanning
1. pushexam_cameron
2. [rawchecker]