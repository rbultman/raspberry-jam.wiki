Ways to create an image:
1. 'Clone' an existing image like [this](https://medium.com/@decrocksam/building-your-custom-raspbian-image-8b54a24f814e).
2. Use [pi-gen](https://github.com/RPi-Distro/pi-gen). See [this how-to article](https://kmdouglass.github.io/posts/create-a-custom-raspbian-image-with-pi-gen-part-1/).
3. ?

Maybe helpful?
1. [Shrinking an image](https://medium.com/platformer-blog/creating-a-custom-raspbian-os-image-for-production-3fcb43ff3630)
2. [Some other notes](https://codebeta.com/creating-a-raspberry-pi-image-81d5768b8a5d) on create a custom image.

Other Notes
1. [Building and installing](https://www.raspberrypi.org/documentation/linux/kernel/building.md) a custom kernel.
2. [Building an RT kernel for the Pi4B](https://lemariva.com/blog/2019/09/raspberry-pi-4b-preempt-rt-kernel-419y-performance-test)
3. [RT audio on Linux](https://wiki.linuxaudio.org/wiki/system_configuration#build_your_own_real-time_kernel)
4. [Using kpartx to mount an image](https://stackoverflow.com/questions/1419489/how-to-mount-one-partition-from-an-image-file-that-contains-multiple-partitions)

Steps
1. Install Raspbian lite image using imager
2. Build the RT Linux kernel for the pi using [these instructions](https://www.raspberrypi.org/documentation/linux/kernel/building.md). But, don't use the `--depth=1` parameter when cloning the repo.  Also, before building, check out the RT branch.  This should result in a bootable SD card, but don't boot it yet.
3. Remove and re-insert the SD card into the computer.  This should mount the boot sector from the card.  Edit the cmdline.txt file and remove the portion that says `init=/usr/lib/raspi-config/init_resize.sh`.  You don't want to cause the card to get expanded initially.  Safely eject the SD card.
4. Boot the pi.  And log in.
5. Install jackd: `sudo apt install --no-install-recommends jackd1`
6. Shut down the pi with this command: `sudo shutdown -h now`.  Once the LEDs stop blinking on the pi, remove power and put the SD card in your computer.
7. Follow the guidelines [from here](https://medium.com/@decrocksam/building-your-custom-raspbian-image-8b54a24f814e) for pulling the image off of the SD card.  This will be the base for the unexpanded image which you will distribute. Remove the SD card once the image has been pulled off.
8. Boot the pi again.  Got into raspi-config and expand the filesystem.
9. Install jacktrip per [these instructions](https://github.com/rbultman/raspberry-jam/wiki).  Only do the part about installing jacktrip for now.
10. Two files will be installed that need to be copied off, `/usr/bin/jacktrip` and `/usr/bin/jacktrip_debug`.  Pull these off using scp or some other means.
11. Remove the SD card from the pi and put it back in your computer.  Use the `dd` command to transfer the pi image from step 3 to the SD card.
12. Boot the pi.
13. Use scp to copy `jacktrip` and `jacktrip_debug` to `/usr/bin/` on the pi.
14. Try to run jackd. If you can't t will tell you what you need to do to get it running.
