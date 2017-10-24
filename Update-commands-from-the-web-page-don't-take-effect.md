This could affect both the cron update system which downloads and updates the scripting system and the web update system that allows users to update the docker containers.

Several lines need to be in the /etc/sudoers file to allow the www-data service to be able to execute the seedbox commands to update the scripts. The bash command below will add the commands to the sudoers file or you may edit it by using visudo and manually inserting the commands.

visudo edit
------------
www-data ALL=(root) NOPASSWD: /etc/seedbox-from-scratch/sfsDecryptTemporaryEncryptedText  

www-data ALL=(root) NOPASSWD: /etc/seedbox-from-scratch/sfsEncryptTemporaryEncryptedText  

www-data ALL=(root) NOPASSWD: /etc/seedbox-from-scratch/sfsGenerateRandomPasswordString  

www-data ALL=(root) NOPASSWD: /etc/seedbox-from-scratch/sfsRunningUserDockerInfo  

www-data ALL=(root) NOPASSWD: /etc/seedbox-from-scratch/updatePlexUserDocker  




bash command
------------
echo "www-data ALL=(root) NOPASSWD: /etc/seedbox-from-scratch/sfsDecryptTemporaryEncryptedText" | sudo tee -a /etc/sudoers > /dev/null  

echo "www-data ALL=(root) NOPASSWD: /etc/seedbox-from-scratch/sfsEncryptTemporaryEncryptedText" | sudo tee -a /etc/sudoers > /dev/null  

echo "www-data ALL=(root) NOPASSWD: /etc/seedbox-from-scratch/sfsGenerateRandomPasswordString" | sudo tee -a /etc/sudoers > /dev/null  

echo "www-data ALL=(root) NOPASSWD: /etc/seedbox-from-scratch/sfsRunningUserDockerInfo" | sudo tee -a /etc/sudoers > /dev/null  

echo "www-data ALL=(root) NOPASSWD: /etc/seedbox-from-scratch/updatePlexUserDocker" | sudo tee -a /etc/sudoers > /dev/null  
