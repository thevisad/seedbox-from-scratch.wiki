https://askubuntu.com/questions/871336/switching-from-ovh-kernel-to-default-kernel-without-reinstalling-ubuntu/871417 
find avalible images:

apt-cache search --names-only linux-image 

#install desired kernel:

apt-get install linux-image-4.4.0-59-generic

#reboot and update grub:

update-grub