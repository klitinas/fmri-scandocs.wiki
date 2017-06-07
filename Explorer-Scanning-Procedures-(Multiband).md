# Explorer Scanning Procedures (Multiband)
Most multiband studies stream data to cameron.  
## Preparation
* In the back room connect the red ethernet cable to the correct network port of cameron [pic].  This will allow data to be transferred to the server as the scan is running.
* Open a terminal on the scanner and log into cameron as user=fmrilab by typing: 
    
    `ssh fmrilab@cameron`  

## Scanning
### Multiband Functional
 1. In the terminal window that is connected to cameron, start service that will start the data streaming by typing  
  
    `scan`  
 2. Make sure that it displays the message that the program is waiting for Scan Prep.  If it aborts after complaining about network problems, make sure that the red ethernet cable in the back room is correctly connected to cameron and the port is flashing red.  

### Multiband DTI Fieldmap
### Multiband DTI
### Others  
* Scan these series as usual