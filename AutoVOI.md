The main script to be run on the scanner is called **voi_calc.sh** and is located in `/export/home1/krisanne_scripts/`.  

TO DO
* Eventually this should probably be called in a recon script.
* If there is an existing `coordinates.ini` file in `/usr/g/bin` on the scanner, need to archive it somehow (now it is just replaced each time.)

USAGE

`voi_calc.sh [EXAMNUM] [SERIESNUM]`

where `EXAMNUM` is the exam number and `SERIESNUM` is the series number of the structural used to get the VOI.

This does the following:

1. Finds location of dicoms for the series
2. Copies dicoms onto server into `/export/subjects/voi_calc/e[EXAM]_s[SERIES]/`
3. Runs remote script `/export/subjects/voi_calc/run_voi_calc.sh` on the copied directory, does the following:
   * Calls `/export/subjects/voi_calc/dcm_anon.py` to create anonymized copy of the dicom directory
   * Zips and encrypts the anonymized directory, result is a zipped file called `upload.zip`
   * Uploads `upload.zip` and `control.ini` files to remote BRP server via curl to run the calculations.  NOTE: it is assumed that a valid `control.ini` file already exists in the directory.  
   * Runs while loop and waits for the calculations to finish.
   * When remote status is set to `complete`, copies `coordinates.ini` from the remote machine.
   * Copies `coordinates.ini` to scanner into `/usr/g/bin`
