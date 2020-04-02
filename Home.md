Welcome to the raspberry-jam wiki!

Raspberry Jam is intended to be a dedicated hardware device for connecting musicians together with low latency for collaboration online.  The minimum requirements to assemble a Raspberry Jam are a Raspberry Pi (and necessary accessories, such as an SD card and power supply) and a soundcard.  A soundcard that connects to the Pi via the 40 pin GPIO header is preferred but not required, but at least 1 input and 1 output on the card are required (a list of suggested cards can be found [here](https://github.com/rbultman/raspberry-jam/wiki/I2S-Raspberry-Pi-Soundcards-with-both-Input-and-Output)).  A USB device can be used, but performance (ie latency) will suffer.  The Raspberry Pi 4 has been the version most tested, but other versions of the Pi should also work.

Starting from a fresh [Raspbian Lite install](https://www.raspberrypi.org/downloads/raspbian/), run the following:

`sudo apt-get install jackd1`

`wget https://raw.githubusercontent.com/rbultman/raspberry-jam/master/install_jacktrip.sh`

`chmod +x install_jacktrip.sh`

`sh install_jacktrip.sh`

