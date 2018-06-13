Download the repository using the following commands on your server. Do not download this to /etc since it will remove any seedbox folders located there causing the script to fail during the copying process.


These instructions assume that you are working from a fresh install of the software. 

Using a SSH client, like PuTTY log into your server and issue the following commands. 
***
sudo apt-get install -y git

cd /opt

sudo git clone https://github.com/thevisad/seedbox-from-scratch

cd seedbox-from-scratch

sudo ./seedbox-from-scratch.sh
![SeedBoxFromScratchTestServer Install started](https://puu.sh/AnaKx/53e372f61c.png)


Answer the install questions that come up about your admin username, password, whether you want the box services installed and the service ports. Make sure to write these ports down, once the script finishes the server will reboot and activate the services on these new ports. 

![SeedBoxFromScratchTestServer Install Done](https://puu.sh/AnaXh/142a364fef.png)


Once the server finishes rebooting you can install your user services on the machine. 
![SeedBoxFromScratchTestServer Service Install Page](https://puu.sh/Anb2p/33e86e585e.png)

Clicking on the User details page will provide the user a list of all services installed on the machine. 
![SeedBoxFromScratchTestServer User Details Page](https://puu.sh/AEGlC/5aaf5515fc.png)


***


Warning, if using OVH make sure to expand the root / for the entire disk and remove the /home folder otherwise you will run out of space for your docker containers. If you failed to do this or wish to use the default drive configuration at OVH, then do the following. [OVH Install correction](https://github.com/thevisad/seedbox-from-scratch/wiki/OMG!-My-OVH-server-says-the-root-drive-is-full!)

![Install step 1](https://puu.sh/wTF5d.png)
![Install step 2](https://puu.sh/wTF6N.png)
![Install step 3](https://puu.sh/wTF6b.png)
