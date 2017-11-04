Steps to enter Adam2/Eva Bootloader via FTP (under construction)

1. Establish a direct connection via ethernet between your Laptop/pc and the Fritz!Box.
2. Set a static IP (NOT! 192.168.178.0, .1, .254 or .255), use for example 192.168.178.3 //Subnet Mask 255.255.255.0
3. Open a terminal: >>ftp  -n 192.168.178.1
4. Power your Fritz!Box. The Power/Info LED is Flashing 3-5 times. This is your window to ftp into the bootloader.
5. Login: user adam2; password adam2. Now you have access to the bootloader.

Continue HowTo flash an image

6. set mode to debug "debug", passive "passive" and binary "bin"
7. "quote MEDIA FLSH"
8. "put 'image' mtd1" wait until finished. Never! write to mtd2, thats your bootloader.
9. "quote REBOOT"
10. "quit" and enjoy your flashed image after reboot.
