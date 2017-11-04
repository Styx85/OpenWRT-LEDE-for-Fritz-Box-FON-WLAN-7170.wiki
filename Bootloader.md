Steps to enter Adam2/Eva Bootloader via FTP (under construction)

1. Establish a direct connection via ethernet between your Laptop/pc and the Fritz!Box.
2. Set a static IP (NOT! ), for example ... //Subnet Mask ...
3. Open a terminal: >>ftp  ....
4. Power your Fritz!Box. The Power/Info LED is Flashing 3-5 times. This is your window to ftp into the bootloader.
5. Login: user adam2; password adam2. Now you have access to the bootloader.

Continue HowTo flash an image

6. set mode to passive "passive" and binary "bin"
7. "quote MEDIA FLSH"
8. "set 'image' mtd1" wait until finished
9. "quote REBOOT"
10. "exit"
