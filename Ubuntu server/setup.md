## Install Ubuntu and create a bootable pen drive.

Install ubuntu server from https://ubuntu.com/download/server.

Install rufus from https://rufus.ie/en/.

Use rufus to create a bootable pen drive. Use a pen drive of atleast 8 gb to prevent lag or overhead.

Now, connect it to the laptop/system you want to install the server. Get in to boot manager of the machine and select the boot drive as the USB. This boot manager will be different in different systems, so be sure to check out the specific key to enter into the boot manager of your system.

Be sure to backup the hardrive of the host system. It will be wiped.

Go through the ubuntu install wizard and when you reach the storage part, be sure to use the entire disk according to the picture below:

##image##

After installation, remove the boot media and press enter.

Run sudo apt update && sudo apt upgrade.


ps: If you find that your system is not booting and is asking for a boot media, enable secure boot in bios and put an administrator and user password there, usually solves it.