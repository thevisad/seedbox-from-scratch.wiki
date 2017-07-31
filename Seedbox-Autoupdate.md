The latest version (SBSINTERNALVERSION=0.0.1.1) of the script has an auto update system built in. This script will now keep the installed version up to date with the github repository. If you installed this script prior to this version (July 28th, 2017) then you will need to do the following to enable this functionality. This will upgrade the scripts and implement the crontask to handle the installation of the updates. 

1. Log into your media server
2. #cd /opt/seedbox-from-scratch
3. #sudo git stash
4. #sudo git pull
5. (sudo crontab -l 2>/dev/null; echo "* */1 * * * /etc/seedbox-from-scratch/cronUpdates >/dev/null 2>&1") | sudo crontab -
6. sudo /opt/seedbox-from-scratch/updateInstalledScripts
