These script can me manually run by the root user or someone in the sudo group and will create a docker container that hosts an application for the user. You may use the following commands when executing this command. 

A config file will be dumped to the users private folder named deluge.txt 

* -u username (should be a user that is configured under the seedbox system. 
* -h hostname to configure this under (should be the same as the seedbox was configured)

MySQL Script has an additional requirement of 
* -rp root password to configure the server with
* -rb Rebuild server - tear down and destroy the old server configs, databases and data

Plex has an additional requirement of 

-pp the plex password used to connect the container plex server to plex.tv
-pu the plex user used to connect the container plex server to plex.tv
