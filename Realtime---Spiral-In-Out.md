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

7.  [MATLAB] set the environment
    * `load rtvars`  [check that iSlices is defined]
    * `setrt_env` [check that roipltflg=1, refpltflg=0]
    * `prep_udpA` [after prep_udp is run on the paradigm machine]

9.  [SHELL] Once all is ready to collect the task runs (either feedback or no feedback), start the streaming.
    * `cd /export/subjects/realtime`
    * `rds_launcher -o stream` [run before scan is prepped]

10.  [MATLAB] Start the monitor to wait for incoming data
      * `in_out_rt_par_monitor`

11.  [SHELL] Once the run is complete, move the data to a subdirectory and give it a meaningful name
      * `./archive_run.sh run_01` 

12.  Repeat steps 9 and 10 for all runs.

13.  [SHELL] Save the ROI information for this subject
      * `cd /export/subjects/realtime/transform`
      * `./archive_transform.sh [SUBJECTNAME]`
 
14.  [SHELL] Copy pfiles from scanner onto the server, as well as structural dicoms.