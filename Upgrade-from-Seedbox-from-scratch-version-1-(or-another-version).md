Warning!!! Executing this will remove scripts and migrate your server from version 1 to version 2. 

Run this script as Root!

Log into your server vis SSH

Change directories and remove the old install of the seedbox from /opt/seedbox-from-scratch, then install the latest version. 

Using git, clone the new repository to /opt/seedbox-from-scratch 
1. cd /opt
2. sudo rm -rf /opt/seedbox-from-scratch
3. sudo git clone https://github.com/thevisad/seedbox-from-scratch

Execute the file /opt/updateSeedBoxServices to upgrade from another version of the seedbox to the latest version. 

This will update all of the scripts on the machine to the latest version. 
