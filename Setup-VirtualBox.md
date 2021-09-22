Download VirtualBox
https://download.virtualbox.org/virtualbox/6.1.26/VirtualBox-6.1.26-145957-Win.exe
Get Ubunut ISO
https://ubuntu.com/download/desktop
Set port forwarding
https://dev.to/developertharun/easy-way-to-ssh-into-virtualbox-machine-any-os-just-x-steps-5d9i


Enable SSH
https://linuxize.com/post/how-to-enable-ssh-on-ubuntu-20-04/
Start virtual machine in Headless mode
C:\Program Files\Oracle\VirtualBox\VBoxHeadless.exe --startvm "<YourNameOfVM>"
Install Putty for SSH connection
https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html
Map host folders



> sudo apt-get install virtualbox-guest-utils
> sudo adduser <youruser> vboxsf
> sudo reboot

Install docker service
https://linuxconfig.org/how-to-install-docker-on-ubuntu-20-04-lts-focal-fossa

Add non root
> 
sudo usermod -aG docker $USER


Test: 
> docker run -d -p 80:80 docker/getting-started

Web test:
127.0.0.1:80

Set SSH keys
https://www.hostinger.com/tutorials/vps/how-to-generate-ssh-keys-on-putty
