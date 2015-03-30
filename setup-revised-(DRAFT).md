1. Download and burn [Cubietruck Ubuntu Trusty SD image](http://mirror.igorpecovnik.com/Cubietruck_Ubuntu_3.4_trusty_3.4.106.zip)
1. Boot, log in as root (pw 1234; this will make you set a new pw)
1. /root/nand-sata-install.sh
  1. Select /dev/nand2 as the root fs device
  1. Say 'ok' to all the prompts. The cubie will reboot. 
  1. After reboot, run /root/nand-sata-install.sh again
  1. Make yourself a nice cup of tea or something. This will take a while. :)
  1. If the progress bar reaches 100% and then seems to hang, try pressing Enter. If the installation is complete, the cubie should then shut down.
1. Leave the cubie off for 30 seconds (I'm unsure whether this is actually needed or not, but it can't hurt).
1. Remove the SD card and turn the cubie back on (just remove the power cable and plug it back in)

1. When installing edX, don't put it in /root, or processes that sudo as non-root will fail when they can't cd to the dir