Download the repository using the following commands on your server. Do not download this to /etc since it will remove any seedbox folders located there causing the script to fail during the copying process.

You need to have a Fresh "blank" server installation.
After that log into your box using a SSH client, like PuTTY and then type the following command.

sudo apt-get install -y git

cd /opt

sudo git clone https://github.com/thevisad/seedbox-from-scratch

cd seedbox-from-scratch

*All scripts should be executable by default, if there is any issue with them you can run ( sudo chmod +x /opt/seedbox-from-scratch/updateExecutables )

sudo ./seedbox-from-scratch.sh



Warning, if using OVH make sure to expand the root / for the entire disk and remove the /home folder otherwise you will run out of space for your docker containers. 
![Install step 1](https://puu.sh/wTF5d.png)
![Install step 2](https://puu.sh/wTF6N.png)
![Install step 3](https://puu.sh/wTF6b.png)
