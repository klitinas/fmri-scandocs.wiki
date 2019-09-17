Unlike other studies, data does not get transferred to the regular servers.  Instead, it needs to go to `fiona`.

1. Complete the scan.

2. Once the scan is complete, transfer the data to fiona. 
    * Outside scanner: run the `dcm2fiona` command on the scanner, giving the exam number as an input:

         `dcm2fiona ####`
    * Inside scanner:  push the data via the browser on the console.

3. If running `dcm2fiona` outside, wait for it to finish before closing the window - it does take a few minutes.