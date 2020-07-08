These instructions are limited to the quickest/simplest way to get started with Raspberry Jam.  There are other options/ways to do things for sure, but this _should_ be the most painless way in our experience.

## Hardware 
* Raspberry Pi 4
* MicroSD Card (see compatible SD card list [here](http://elinux.org/RPi_SD_cards))
* MicroSD Card Reader (optional - for installing Raspberry Jam if your computer doesn't have a sdcard slot)
* 5.1V 3A USB-C for Pi 4
* Soundcard - Either [Fe-pi](https://fe-pi.com/products/fe-pi-audio-v1) or [Audio Injector Stereo](https://www.amazon.com/Sound-Card-Raspberry-inbuilt-microphone/dp/B01HCC0210/).  Both Fe-pi and Audio Injector stereo have line-in and line-out, and they are about the same price.  The main difference is that the Fe-pi has a headset mic input and the Audio Injector has an onboard mic.  If you'd like to use a headset, I'd recommend the Fe-pi, if you want to pick up the sound of your room without an external mic, I'd recommend the Audio Injector.
* Ethernet cable for connection to your router (Wifi is not an option)

## Installation
### Download
Download the latest Raspberry Jam SD card image from [here](https://github.com/rbultman/raspberry-jam/releases)
### Extract
Once you have downloaded your SD card image you need to extract it using a program such as 7-Zip. You will extract the downloaded .gz file and the extracted file will be a .img file.

To extract from the command line, you can type the following into a Terminal window, placing X with version you downloaded:

gunzip .img.gz

### Install
To install the Raspberry Jam SD image on your MicroSD card. (You may need a MicroSD card reader to plug it into your computer)

For Windows you can use a Etcher, Win32DiskImager or Raspberry Pi Imager
For macOS you can use Etcher, Apple Pi Baker or Raspberry Pi Imager
For Linux you can use dd command, Etcher or Raspberry Pi Imager.
See the official Raspberry Pi "WRITING AN IMAGE TO THE SD CARD" instructions.

