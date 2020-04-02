Welcome to the raspberry-jam wiki!

Starting from a fresh Raspbian Lite install, run the following:

`sudo apt-get install jackd1`

`wget https://raw.githubusercontent.com/rbultman/raspberry-jam/master/install_jacktrip.sh`

`chmod +x install_jacktrip.sh`

`sh install_jacktrip.sh`

###  Notes for using Fe-Pi
Configuring Fe-Pi Audio is done using Device Tree overlays.

To do this, you must edit /boot/config.txt and add the following lines...

`dtoverlay=fe-pi-audio`

If you want the on-board Raspberry Pi sound devices(HDMI, 3.5mm jack) to be disabled then change...

`dtparam=audio=on` to `dtparam=audio=off`

Run the following command to edit the file.

`sudo nano /boot/config.txt`

Reboot the Raspberry Pi.

Update the kernel to fix a bug preventing LINE-IN:

`sudo rpi-update`