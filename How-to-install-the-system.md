Download the repository using the following commands on your server. Do not download this to /etc since it will remove any seedbox folders located there causing the script to fail during the copying process.

cd /opt

sudo git clone https://github.com/thevisad/seedbox-from-scratch

cd seedbox-from-scratch

*All scripts should be executable by default, if there is any issue with them you can run ( sudo chmod +x /opt/seedbox-from-scratch/updateExecutables )

sudo ./seedbox-from-scratch.sh
