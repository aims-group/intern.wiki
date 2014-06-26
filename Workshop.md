### Copying file to and from another computer
* **Definitions**
  * username - your username
  * computername - the hostname of the computer
  * shortcut-name - an abbreviated version of the host name
  * scp - secure copy	
  * dir - directory	
  * file - any .txt .cpp ....	

####Long Way
##### Pushing to remote computer

    scp file username@computername.llnl.gov:dir/file

##### Pulling from remote computer

    scp username@computername.llnl.gov:dir/file file	

##### Logging into a remote computer

    ssh username@computername.llnl.gov

####Short Way
##### Edit your ssh config file

    user$ vim ~/.ssh/config	

Add the following to the file

    Host shortcut-name	
    Hostname computername.llnl.gov
    User username

Once you save and exit, source the file

    user$ source ~/.ssh/config
 
##### Pushing to remote computer

    scp file shortcut-name:dir/file

##### Pulling from remote computer

    scp shortcut-name:dir/file file 

    