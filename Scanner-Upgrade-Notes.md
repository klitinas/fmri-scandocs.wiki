## Configure scanner host
* Permissions
  * `chmod 700 ~/.ssh`
  * `chmod 755 ~/`
* Restore .cshrc file
We set specific paths and aliases in the .cshrc file so we need to restore it from a backup:
  * `cd ~`
  * `mv .cshrc .cshrc.backup`
  * `scp -rp fmrilab@192.168.1.5:/export/home/fmrilab/krisanne_test/20180508_scanner_backup/.cshrc ./`


## SSH Keys
1. `cd ~`
2. There should be a backed up .ssh directory on the server (in this case, romero).  Copy it here:
`scp -rp fmrilab@192.168.1.5:/export/home/fmrilab/krisanne_test/20180508_scanner_backup/.ssh ./`
3. There should now be a `~/.ssh` directory with a bunch of keys (id_rsa*), a config file, etc. 
4. Make sure the .ssh directory has 700 permissions.
5. Test to make sure ssh keys work in both directions for all users.
    * On scanner
      * `ssh fmritransfer@192.168.1.5`
      * `ssh rysm@192.168.1.5`
      * `ssh fmritech@192.168.1.5`
      * `ssh hammondcol@192.168.1.5`
    * On main server (romero), `su` to each of the above users and verify that logging into the scanner is passwordless
      * `ssh sdc@192.168.1.15`

## Scanner Scripts
1. Make log directory
`mkdir /export/home1/krisanne_stuff/`
2. Copy backed up scripts from the server into /export/home1.  The result should be a directory of scripts with path `/export/home1/krisanne_scripts/`.

    * `cd /export/home1`
    * `scp -rp fmrilab@192.168.1.5:/export/home/fmrilab/krisanne_test/20180508_scanner_backup/krisanne_scripts ./` 

## Fix Known Hosts
