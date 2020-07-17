|                        | <sub>Analog I/O</sub> | <sub>Balanced I/O</sub> | <sub>Digital I/O</sub> | <sub>Headset/ Electret Mic In</sub> | <sub>Onboard Mic</sub> | <sub>Physical Volume Controls</sub> | <sub>Tested with Raspberry-Jam</sub> | <sub>Notes</sub> |
|------------------------|------------|--------------|-------------|-------------------------|-------------|--------------------------|---------------------------|-------|
| [Fe-Pi Audio V1](https://fe-pi.com/products/fe-pi-audio-v1)                 |      X     |              |             |            X            |            |                          |             X             |  [Notes](#fe-pi)      |
| [Hifiberry DAC+ ADC](https://www.hifiberry.com/shop/boards/hifiberry-dac-adc/)     |      X     |      X*      |             |                         |             |                          |             X             |   <sub>*Balanced input is on a header</sub>    |
| [Hifiberry DAC+ ADC Pro](https://www.hifiberry.com/shop/boards/hifiberry-dac-adc-pro/) |      X     |      X*      |             |            X            |             |                          |                           |    <sub>*Balanced input is on a header</sub>    |
| [Hifiberry Digi+ I/O](https://www.hifiberry.com/shop/boards/hifiberry-digi-io/)   |            |              |      X      |                         |             |                          |                           |       |
| [Hifiberry DAC+ DSP](https://www.hifiberry.com/shop/boards/hifiberry-dac-dsp/)     |            |              |      X      |                         |             |                          |                           |       |
| [Audio Injector Stereo](http://www.audioinjector.net/rpi-hat)  |      X     |              |             |                         |      X      |             X            |             X             |       |
| [Audio Injector Ultra Soundcard](http://www.audioinjector.net/rpi-ultra)  |      X     |       X      |             |                         |             |                          |                           |       |
| [Blokas Pisound](https://blokas.io/pisound/)         |      X     |              |             |            X            |             |             X            |                           |       |

###  <a name="fe-pi"></a>Notes for using Fe-Pi


***


Configuring Fe-Pi Audio is done using Device Tree overlays.

To do this, you must edit /boot/config.txt and add the following lines...

`dtoverlay=fe-pi-audio`

If you want the on-board Raspberry Pi sound devices(HDMI, 3.5mm jack) to be disabled then change...

`dtparam=audio=on` to `dtparam=audio=off`

Run the following command to edit the file.

`sudo nano /boot/config.txt`

Reboot the Raspberry Pi.

Update the kernel to fix a bug preventing LINE-IN (this step is not necessary is if using the Raspberry-Jam image):

`sudo rpi-update`