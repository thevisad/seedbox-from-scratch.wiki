This script can me manually run by the root user or someone in the sudo group and will create a docker container that hosts a Plex server for the user. You may use the following commands when executing this command. 

A config file will be dumped to the users private folder named plex.txt 

* -u username 
* -h hostname to configure this under (should be the same as the seedbox was configured)
* -pp the plex password used to connect the container plex server to plex.tv
* -pu the plex user used to connect the container plex server to plex.tv