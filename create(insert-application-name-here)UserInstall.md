These scripts can be manually run by the root user or someone in the sudo group and will create a docker container that hosts an application for the user. You may use the following commands when executing this command. 

A config file will be dumped to the users private folder named servicename.serviceinfo (i.e. plex.serviceinfo). The web system will display this to the user on their services page. All scripts have a username requirement, which must be an actual username that was created using the createSeedboxUser script. 

* -u username (should be a user that is configured under the seedbox system. 

MySQL Script (deprecated) has an additional requirement of 

* -rp root password to configure the server with
* -rb Rebuild server - tear down and destroy the old server configs, databases and data


Plex has an additional requirement of 

* -pp the plex password used to connect the container plex server to plex.tv
* -pu the plex user used to connect the container plex server to plex.tv
