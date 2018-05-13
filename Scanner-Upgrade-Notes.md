## Backup locations 
We should make a backup of important files so that we can restore them after the upgrade is complete.  Here are the current locations to use.  Examples in the seconds below show commands for inside scanner, but the syntax is the same for outside.
* Inside scanner: `romero` along `/export/home/fmrilab/krisanne_test/20180508_scanner_backup`
* Outside scanner: `toro` along `/export/krisanne/20180512_scanner_backup`
## Server accounts
Below are the accounts that are currently in use for day to day transfer and processing.  SSH keys and scripts need to be configured to work for all.
  * romero
    * fmritransfer
    * fmritech
    * fmrilab
    * rysm
    * hammondcol
  * cameron
    * fmrilab
  * toro
    * fmritransfer
    * fmrilab
    * fmritech
    * rysm

## IP addresses
Below are the IP addresses for the scanners and servers
* Scanners
  * Inside:  `192.168.1.15`
  * Outside: `10.0.1.1`
* Servers
  * romero:  `192.168.1.5`
  * cameron: `10.0.1.40` and `141.213.95.110`
  * toro: `10.0.1.40`

## Configure scanner host
* Permissions
  * `chmod 700 ~/.ssh`
  * `chmod 755 ~/`
* Restore .cshrc file.  We set specific paths and aliases in the .cshrc file so we need to restore it from a backup:
  * `cd ~`
  * `mv .cshrc .cshrc.backup`
  * `scp -p fmrilab@192.168.1.5:/export/home/fmrilab/krisanne_test/20180508_scanner_backup/.cshrc ./`
* Recon scripts:  Recon scripts used for file transfer, etc. all are numbered in the 500s (e.g. recon501, recon507).  The one exception is recon4444 which is hardcoded for ABCD protocols.  Restore these from a backup into `usr/g/bin`
  * `cd /usr/g/bin`
  * `scp -p fmrilab@192.168.1.5:/export/home/fmrilab/krisanne_test/20180508_scanner_backup/bin/recon5* ./`
  * `scp -p fmrilab@192.168.1.5:/export/home/fmrilab/krisanne_test/20180508_scanner_backup/bin/recon4444 ./`

## Fix Known Hosts
* On the server, `su` to each user account that is currently in use (see Server Accounts above)
* For each of the users, edit the file `~/.ssh/known_hosts`.  Remove the line with the scanner IP address:
  * Inside:  `192.168.1.15`
  * Outside: `10.0.1.1`

## SSH Keys
1. `cd ~`
2. There should be a backed up .ssh directory on the server (in this case, romero).  Copy it here:
`scp -rp fmrilab@192.168.1.5:/export/home/fmrilab/krisanne_test/20180508_scanner_backup/.ssh ./`
3. There should now be a `~/.ssh` directory with a bunch of keys (id_rsa*), a config file, etc. 
4. Make sure the .ssh directory has 700 permissions.
5. Test to make sure ssh keys work in both directions for all users on the servers.
    * On scanner
      * `ssh fmritransfer@192.168.1.5`
      * `ssh fmrilab@192.168.1.5`
      * `ssh rysm@192.168.1.5`
      * `ssh fmritech@192.168.1.5`
      * `ssh hammondcol@192.168.1.5`
      * `ssh fmrilab@10.0.1.40` (cameron)
    * On servers, `su` to each of the in-use user accounts and verify that logging into the scanner is passwordless
      * `ssh sdc@192.168.1.15`

## Scanner Scripts
1. Make log directory
`mkdir /export/home1/krisanne_stuff/`
2. Copy backed up scripts from the server into /export/home1.  The result should be a directory of scripts with path `/export/home1/krisanne_scripts/`.

    * `cd /export/home1`
    * `scp -rp fmrilab@192.168.1.5:/export/home/fmrilab/krisanne_test/20180508_scanner_backup/krisanne_scripts ./` 
