Warning!!! Executing this will remove scripts and migrate your server from version 1 to version 2. 

Run this script as Root!

Log into your server vis SSH

Change directories and remove the old install of the seedbox from /opt/seedbox-from-scratch, then install the latest version. 

Using git, clone the new repository to /opt/seedbox-from-scratch 
1. cd /opt
2. sudo rm -rf /opt/seedbox-from-scratch
3. sudo git clone https://github.com/thevisad/seedbox-from-scratch
4. Execute /etc/seedbox-from-scratch/updateSeedboxToVersion2
5. Execute /etc/seedbox-from-scratch/updateSeedboxUsers

Your server should now be up to date and you can now access your private services page at https://yourserveriphere/private logging in with your original username and password. 