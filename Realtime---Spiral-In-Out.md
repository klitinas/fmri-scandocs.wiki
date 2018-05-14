1. Log into toro/cameron as fmrilab.  Change directories into `/export/subjects/realtime`.

2.  Open a second terminal window and log onto toro/cameron as fmrilab again.  Change directories into `/export/subjects/realtime` and start up matlab.

3.  [MATLAB] add `/export/subjects/realtime/mfiles` to your path.

4.  [SCANNER] collect overlay and short pfile 

5.  [SHELL] After the short pfile is run, recon508 script will start automatically.  Wait for it to finish.  When it is completed, three files will have been created:
    * `/export/subjects/realtime/fmfile.mat`
    * `/export/subjects/realtime/rtvars.mat`
    * `/export/subjects/realtime/transform/run_01.nii` 

6.  [SHELL] SPGR should be in process of being collected at this point.  Once recon508 is complete, generate the ROI. 

    * `cd /export/subjects/realtime/transform`
    * `./getresampledroi.sh [EXAMNUM] [OVERLAYSERIESNUM]`

