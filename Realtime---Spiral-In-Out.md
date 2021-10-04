 ## Procedure

For REMOTE control: On the windows machine designated for accessing remote machines, start Nomachine and log into `argento.engin.umich.edu`. The following instructions are all to be done within that connection.

***

1. Log into toro as realtime and change directories into `/export/subjects/realtime`. There is a shortcut on the linux computer in the control room.  Launch a terminal window and type `realtime`.  It will prompt for the password.

2. Make sure that the 10 network is enabled. If not, enable with `neton`.  The tech should be able to take care of this step.

3.  Open a second terminal window and log onto toro again via the `realtime` shortcut.  Start up matlab (type shortcut `mnn` to do so).  This should also automatically start a pool of workers for reconstruction.

4.  [SCANNER] collect overlay and short pfile 

5.  [SHELL] After the short pfile is run, recon508 script will start automatically.  Wait for it to finish.  When it is completed, these files will have been created (among others).  An FSL window with the overlay and ROI should come up on the scanner.
    * `/export/subjects/realtime/fmfile.mat`
    * `/export/subjects/realtime/rtvars.mat`
    * `/export/subjects/realtime/transform/run_01.nii` 
    * `/export/subjects/realtime/transform/invnacc_both_5.nii`
    * `/export/subjects/realtime/transform/resampled_subj_nacc5mask.nii`

    NOTE: If running remotely, once the FSL window pops up on the scanner with the overlay, you can view it as well.  From the SHELL window, type `show_roi` to bring it up.

6.  [MATLAB] set the environment
    * `setrt_env` [check that roipltflg=1, refpltflg=0]. Also now does the `load rtvars` that used to be done separately.
    * `prep_tcpserver` [after prep_tcp is run on the paradigm machine]

7.  [SHELL] Once all is ready to collect the task runs (either feedback or no feedback), start the streaming. 
    * `cd /export/subjects/realtime`
    * `stream` [run before scan is prepped (VERY IMPORTANT)]

8.  [MATLAB] Start the monitor to wait for incoming data
      * `in_out_rt_par_monitor`

9.  Repeat steps 7 and 8 for all runs.  

Notes for if a run is aborted:
* Stop the scan BEFORE stopping the streaming
* Delete or move stream.data somewhere aside from /export/subjects/realtime by executing the `abort` command on the command line.

 

10.  Make sure all pfiles, dicoms, and physio files are saved at the end of the scan.


***
 ## Troubleshooting
Below are possible scenerios of things that may go wrong and steps to try to continue the scan.
1. Setup/ROI generation phase
* pfile does not show up in `/export/subjects/realtime` on toro

    On scanner, have tech run `nacc_prep.sh`
* pfile is there, but overlay is missing

    Have the tech run (on the scanner) `retry_nacc_overlay <EXAMNUM>`

* ROI does not get generated

    On toro as user=realtime, run `retry_makeroi.sh` command

2. Data streaming
If there are issues with data streaming and there is time, have the tech reboot or do a TPS reset on the scanner.
