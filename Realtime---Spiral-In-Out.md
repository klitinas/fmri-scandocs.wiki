1. Log into toro as fmrilab.  Change directories into `/export/subjects/realtime`.

2. Make sure that the 10 network is enabled. If not, enable with `neton`

3.  Open a second terminal window and log onto toro as fmrilab again.  Change directories into `/export/subjects/realtime` and start up matlab (type shortcut `mnn` to do so).

4.  [MATLAB] add `/export/subjects/realtime/mfiles` to your path.

5.  [SCANNER] collect overlay and short pfile 

6.  [SHELL] After the short pfile is run, recon508 script will start automatically.  Wait for it to finish.  When it is completed, these files will have been created (among others).  An FSL window with the overlay and ROI should come up on the scanner.
    * `/export/subjects/realtime/fmfile.mat`
    * `/export/subjects/realtime/rtvars.mat`
    * `/export/subjects/realtime/transform/run_01.nii` 
    * `/export/subjects/realtime/transform/invnacc_both_5.nii`
    * `/export/subjects/realtime/transform/resampled_subj_nacc5mask.nii`


7.  [MATLAB] set the environment
    * `load rtvars`  [check that iSlices is defined]
    * `setrt_env` [check that roipltflg=1, refpltflg=0]
    * `prep_tcpserver` [after prep_tcp is run on the paradigm machine]

8.  [SHELL] Once all is ready to collect the task runs (either feedback or no feedback), start the streaming. 
    * `cd /export/subjects/realtime`
    * `rds_launcher -o stream` [run before scan is prepped (VERY IMPORTANT)]

9.  [MATLAB] Start the monitor to wait for incoming data
      * `in_out_rt_par_monitor`

10.  Repeat steps 9 and 10 for all runs.  

    Notes for if a run is aborted:
        * Stop the scan BEFORE stopping the streaming
        * Delete or move stream.data somewhere aside from /export/subjects/realtime.

 

11.  Make sure all pfiles, dicoms, and physio files are saved at the end of the scan.
 