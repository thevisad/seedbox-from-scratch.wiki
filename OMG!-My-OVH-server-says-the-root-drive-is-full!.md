If you selected the default OVH/SoyouStart/Kimsufi server configuration then you likely have a 20 GB / partition. This creates a small issue as the Docker containers get larger in size and fill the temp space in the / partition. There is a work around for this. You can execute the following file to stop, move and then start your Docker container services. This will move them to the /home partition where your users folders reside. 


/etc/seedbox-from-scratch/sfsOVHCorrectInstall

