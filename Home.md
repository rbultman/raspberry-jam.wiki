Welcome to the raspberry-jam wiki!

Raspberry Jam is intended to be a dedicated hardware device for connecting musicians together with low latency for collaboration online.  The minimum requirements to assemble a Raspberry Jam are a Raspberry Pi (and necessary accessories, such as an SD card and power supply) and a soundcard.  A soundcard that connects to the Pi via the 40 pin GPIO header is preferred but not required, but at least 1 input and 1 output on the card are required (a list of suggested cards can be found [here](https://github.com/rbultman/raspberry-jam/wiki/I2S-Raspberry-Pi-Soundcards-with-both-Input-and-Output)).  A USB device can be used, but performance (ie latency) will suffer.  The Raspberry Pi 4 has been the version most tested, but other versions of the Pi should also work.  An internet connection is also required.  A wired connection is highly recommended.

This tutorial assumes a basic knowledge of working with a Raspberry Pi, such as how to load an SD card image onto an SD card, etc.  If you are completely unfamiliar with a Raspberry Pi there are many resources available on how to get started.

Starting from a fresh [Raspbian Lite install](https://www.raspberrypi.org/downloads/raspbian/), run the following:

`sudo apt-get install jackd1`

`wget https://raw.githubusercontent.com/rbultman/raspberry-jam/master/install_jacktrip.sh`

`chmod +x install_jacktrip.sh`

`sh install_jacktrip.sh`

The result of these commands will be a system that is ready to attempt a connection, using the standard kernel.  Performance can be improved by building a realtime kernel.  Our intent is to eventually host an SD card image that is already prepared with the realtime kernel, in the meantime the standard kernel will function or building the real-time kernel can be attempted (some notes on that process can be found [here](https://github.com/rbultman/raspberry-jam/wiki/Custom-Pi-Image-Notes)).

