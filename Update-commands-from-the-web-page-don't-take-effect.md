Several lines need to be in the /etc/sudoers file to allow the www-data service to be able to execute the seedbox commands to update the scripts. The script below will add the commands to the sudoers file or you may edit it by using visudo and manually inserting the commands.

Commands
`www-data ALL=(root) NOPASSWD: /etc/seedbox-from-scratch/sfsDecryptTemporaryEncryptedText
www-data ALL=(root) NOPASSWD: /etc/seedbox-from-scratch/sfsEncryptTemporaryEncryptedText
www-data ALL=(root) NOPASSWD: /etc/seedbox-from-scratch/sfsGenerateRandomPasswordString
www-data ALL=(root) NOPASSWD: /etc/seedbox-from-scratch/sfsRunningUserDockerInfo
www-data ALL=(root) NOPASSWD: /etc/seedbox-from-scratch/updatePlexUserDocker`



Script
`echo "www-data ALL=(root) NOPASSWD: /usr/sbin/repquota" | tee -a /etc/sudoers > /dev/null
echo "www-data ALL=(root) NOPASSWD: /etc/seedbox-from-scratch/sfsDecryptTemporaryEncryptedText" | tee -a /etc/sudoers > /dev/null
echo "www-data ALL=(root) NOPASSWD: /etc/seedbox-from-scratch/sfsEncryptTemporaryEncryptedText" | tee -a /etc/sudoers > /dev/null
echo "www-data ALL=(root) NOPASSWD: /etc/seedbox-from-scratch/sfsGenerateRandomPasswordString" | tee -a /etc/sudoers > /dev/null
echo "www-data ALL=(root) NOPASSWD: /etc/seedbox-from-scratch/sfsRunningUserDockerInfo" | tee -a /etc/sudoers > /dev/null
echo "www-data ALL=(root) NOPASSWD: /etc/seedbox-from-scratch/updatePlexUserDocker" | tee -a /etc/sudoers > /dev/null`