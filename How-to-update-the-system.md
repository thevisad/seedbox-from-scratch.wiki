* These update instructions are only for the SBS Mod 2 version. 

Execute the following on your server to download the latest build and push to the install location. Do **not** run this inside the /etc/seedbox-from-scratch as you will wipe our your data. 


cd /opt/seedbox-from-scratch

sudo git reset --hard (this only needs to be done if you have editted any scripts_

sudo git pull 

*All scripts should be executable by default, if there is any issue with them you can run ( sudo chmod +x /opt/seedbox-from-scratch/updateInstalledScripts )

sudo ./updateInstalledScripts
