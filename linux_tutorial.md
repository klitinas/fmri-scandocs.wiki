
This is a quick and in-progress training tutorial for fMRI Lab techs that focuses on getting familiar with the Linux command line in general as well as some lab-specific items.

###  Exercises
  

1. Log into tykwer as user=fmrilab, the Linux computer in the control room located to the right of the scanner console.  Note: fmrilab is probably already logged in, so you should not have to do anything.

2. Open a terminal.  You should be able to right-click on the Desktop and select “Open terminal”


3. You should end up with a command prompt like this: 

    [fmrilab@tykwer ~]$ 

    Here, it shows who you are (fmrilab), which machine (tykwer), and which directory you are located in. The ‘~’ is shorthand for the user’s home directory, similar to ‘My Documents’ on a Windows computer, for example.

4. Verify your location. Type `pwd` and press Enter. `pwd` stands for ‘present working directory’ and this should tell you that you are in `/home/fmrilab/`. 


5. List out the contents of /home/fmrilab with `ls -lrt`.  Near the bottom you’ll see a line containing `commandline_practice`.  That is the directory containing most of the contents of this tutorial and we need to enter it.  


6. To change into that directory, type `cd commandline_practice`. `cd` stands for ‘change directory’.  Tip for general command line usage:  you can type `cd` and then start to type the ‘commandline_practice’ part.  If you just get as far as the ‘co’ you can then hit the TAB key and it should autocomplete for you. This can greatly lessen the amount of typing that you need to do.

7. Now you can verify that you’ve changed locations by executing the `pwd` command.  


8. List the contents with `ls -lrt`.  You should see a `config` file in there.  That contains a few things to get set up for this tutorial.  Type `. ./config` to get everything situated.  Again, you can hit the TAB after just typing `. ./c` and see if it autocompletes.  If it does not, type another character or two `. ./co` until it does.  


9. Make a new directory with the `mkdir` command.  Type `mkdir my_subdir`. 


10. Look at the contents of the new directory with `ls -lrt my_subdir`.  As expected, there is nothing in there yet since it has just been created. 

11. There is a text file called “sample_file.txt” in the commandline_practice directory.  An easy way to read it is with `cat`.  Type `cat sample_file.txt` to see the contents. 


12. Another way to view a file is with the `gedit` tool, which is similar to notepad in Windows.  Type `gedit sample_file.txt` to look at it that way.  When finished, close the gedit window.  This can be a more suitable option for viewing longer files than `cat`, so that your command window does not get bombarded with a file that’s many thousands of lines.  


13. Try renaming the text file with the `mv` command.  Type `mv sample_file.txt my_sample_file.txt`.  Doing `ls -lrt` should show the file with the updated my_sample_file.txt name.


14. Now, copy the sample file to your newly created directory with the `cp` command. Type `cp my_sample_file.txt my_subdir/`.  List the contents of my_subdir again and you should see the text file in the result.

15. There is also a ‘subjects’ directory in commandline_practice.  Type `cds` to change directories into subjects/.  `cds` is a shortcut that we have on our servers (epyc, toro) that, longhand, is simply: `cd /export/subjects/scratch`.  That gets you where the subject data is transferred to from the scanner.  (for this tutorial, this is not actual subject data but just a basic mockup)


16. List out the contents of the subjects directory (`ls -lrt`).  There are several subject folders.  Our convention is that the subject folder will be named with a combination of the patient ID typed into the scanner and the exam number.  The exam number is assigned by the scanner and is incremented by 1 with each new exam.  

17. We’ve been using the `ls -lrt` method to list contents.  There are other options that, based on need, can also be helpful.  Try these:


    * `ls`: without the ‘-lrt’, just lists in alphabetical order the contents of a directory.  It can be useful when you do not care about timestamp but simply want to see the whole list.


    * `ls bmh*`:  This lists contents of any directory starting with ‘bmh’.  


    * `ls -d bmh*`:  Similar to (b), only considers directories starting with ‘bmh’; however, just lists the directory names themselves rather than the contents of all of them. 


    * `ls -d *_088*`:  Lists all subject directories containing the character string “*_088*”.  In this case, it lists all subject folders pertaining to exam numbers 8800-8899.  Filters like this can be useful when searching for specific data. 

18. Change directories into bmh19stu10124_08949.  This has some actual subject data for this subject and is representative to what you would see on epyc/toro.  TIP: With these subject directories it helps to use the TAB completion trick.  Or, you can use similar filtering as with the `ls` command to ease up on typing.  If you type `cd bmh*8949`, and that’s the only directory that matches that pattern, it should get you to the right place.  (you can then use the pwd command to verify)


19. Look in dicom/ (`ls dicom` for simple list, or `ls -lrt dicom` to list in order of timestamp).  Here, you will see all of the subdirectories containing DICOM files for each series that collected DICOM.  They are named according to series number, e.g. s00006 has files from series #6.   NOTE: most data is now collected as DICOM format.  


20. Exceptions to DICOM include functional spiral and spectroscopy.  These are stored as pfiles and are transferred into the raw subfolder. Look in raw/pfiles (ls raw/pfiles) for an example.

21. Most functional data also comes with physio files.  We get 4 files per run.  See in raw/physio/ for those.


22. Look at the raw/raw_data_cross_reference.dat file (either with `cat` or with `gedit`).  This can be a useful one to know about.  As data is transferred from the scanner scripts read into the files and append information to this text file, one line per series.  It contains series number, subject ID (should be the same throughout), date/time, series description, and any associated physio files.   


###  Useful scripts cheat sheet
See [diagram](https://docs.google.com/presentation/d/1KoFAE01wWQOp-9rUesQlOx9z08xGZnputjbQlD6hhlw/edit?usp=sharing) for simple schematic
* SCANNER
    * `mbpush [EXAM]`: transfers raw k-space data to epyc/toro
    * `dcm2fiona [EXAM]`: outside scanner only, transfers ABCD data to fiona 
    * `cs`: shortcut to cleanscanner command, removes pfiles and physio files from scanner (note: make sure you have done all of the transfer before executing this)

* SERVER (epyc/toro)
    * `fetchexam [EXAM]`: pulls dicoms and pfiles from scanner to server
    * `listraw`:  lists pfiles currently sitting on scanner
    * `scan_stab`: starts stability data streaming 




