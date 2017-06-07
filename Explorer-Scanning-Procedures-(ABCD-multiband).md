The ABCD study requires data transfer to the fiona box.  
## Preparation
1. In the back room connect the red ethernet cable to the one of the open ports of the network switch to the left of the server rack.  This will allow data to be transferred to fiona as the scan is running. Leave this connection intact for the entire exam. ![](https://github.com/klitinas/fmri-scandocs/blob/master/fiona_10net.png)
## Scanning
1.  Complete the scanning for the subject as usual.  

## Post-Scanning

1.  Wait at least 30 minutes after the exam has ended.  Or, if it's the last scan of the day, you can wait until the following morning.

2.  On the scanner command line, run  

    `multibandclean <EXAMNUMBER>`  where the exam number is the ABCD scan you just finished, e.g.:  

    `multibandclean 5558`  

That script can take up to 8 minutes to run.  It will be important to leave it running and do not close the window until it gives the message that it is all done.  If it gives an error message that files are still tarring or not done copying, wait a few minutes and try it again.