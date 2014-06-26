### Copying file to and from another computer
* **Definitions**
  * scp - secure copy	
  * user - your ecst log in name
  * computername - the hostname of the computer
  * dir - directory	
  * file - any .txt .cpp ....	

####Long Way
##### Pushing to remote computer

    scp file user@computername.llnl.gov:dir/file

##### Pulling from remote computer
    scp user@computername.llnl.gov:dir/file file	

##### Logging into a remote computer
    ssh user@computername.llnl.gov

    