This script can me manually run by the root user or someone in the sudo group and will create a docker container that hosts a APPLICATION for the user. You may use the following commands when executing this command. 

A config file will be dumped to the users private folder named APPLICATION.txt 

* -u username 
* -h hostname to configure this under (should be the same as the seedbox was configured)
* -rp root password to configure the server with
* -rb Rebuild server - tear down and destroy the old server configs, databases and data