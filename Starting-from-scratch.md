Starting from scratch

Starting from a fresh [Raspbian Lite install](https://www.raspberrypi.org/downloads/raspbian/), install your soundcard per the instructions from the manufacturer and then run the following:

`sudo apt-get install jackd1`

`wget https://raw.githubusercontent.com/rbultman/raspberry-jam/master/install_jacktrip.sh`

`chmod +x install_jacktrip.sh`

`sh install_jacktrip.sh`

The result of these commands will be a system that is ready to attempt a connection, using the standard kernel.  Performance can be improved by building a realtime kernel.  Our intent is to eventually host an SD card image that is already prepared with the realtime kernel, in the meantime the standard kernel will function or building the real-time kernel can be attempted (some notes on that process can be found [here](https://github.com/rbultman/raspberry-jam/wiki/Custom-Pi-Image-Notes)).