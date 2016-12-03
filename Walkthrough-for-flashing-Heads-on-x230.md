Hardware:
* Raspberry Pi 3 Model B
* wires
* Pomona 8-SOIC chip clip

# Building Heads

in dedicated Fedora 23 `heads` qube:

1. increase size of qube to `5120 MB`
2. `sudo dnf install @development-tools bison clang flex m4 zlib zlib-devel perl-Digest perl-Digest-MD5`
3. [Download Heads](https://github.com/osresearch/heads)
  - unzip if necessary
4. Edit the makefile following [this comment](https://github.com/osresearch/heads/issues/33#issuecomment-249731810)
 - comment out the line `initrd_bins += initrd/bin/dmsetup` so: `#initrd_bins += initrd/bin/dmsetup`
5. build Heads
  - run `make` in heads folder
6. `x230.rom` created 

# Install Qubes OS on to-be-flashed x230

Follow the official instructions for installing Qubes on the to-be-flash x230: https://www.qubes-os.org/doc/installation-guide/

# Set up Raspberry Pi

1. install [Raspbian](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md)
2. Enable SPI by Start Menu >  Preferences > Raspberry Pi Configuration, select Interfaces, then select Enabled for SPI. or through command line with `sudo raspi-config`, enable SPI under Advanced and then spidev will be enabled.

# install Flashrom

* following: https://libreboot.org/docs/install/rpi_setup.html

3. `sudo apt-get update`
4. `sudo apt-get install libusb-1.0`
4. download [latest stable version of Flashrom](https://download.flashrom.org/releases/flashrom-0.9.9.tar.bz2) and [its associated signature](https://download.flashrom.org/releases/flashrom-0.9.9.tar.bz2.asc)
5. download coreboot/flashrom developer keys: `gpg --recv-keys 0x45D34CCF6785FC01 0x918F0230023DF00B`
6. verify flashrom `gpg --verify flashrom-0.9.9.tar.bz2.asc flashrom-0.9.9.tar.bz2`
7. extract `tar -xf flashrom-0.9.9.tar.bz2`
6. `cd flashrom`
7. `make`

turn off raspberry pi

# Connect Pomona clip to Raspberry Pi

* https://www.coreboot.org/Board:lenovo/x230#Flashing
* http://elinux.org/RPi_Low-level_peripherals#Model_A.2B.2C_B.2B_and_B2
* https://www.bios-mods.com/forum/Thread-Thinkpad-X230-Can-t-read-BIOS-CHIP-using-Raspberry-PI-and-8pin-CLIP
* chip is supposedly (need to confirm):
* [MX25L3206E, page 7](http://www.zlgmcu.com/mxic/pdf/NOR_Flash_c/MX25L3206E_DS_EN.pdf)
* WP and HOLD should go to 3.3V? - https://www.bios-mods.com/forum/Thread-Thinkpad-X230-Can-t-read-BIOS-CHIP-using-Raspberry-PI-and-8pin-CLIP
* https://www.bios-mods.com/forum/Thread-REQUEST-Lenovo-Thinkpad-X230-Whitelist-removal?pid=91787#pid91787
* https://www.raspberrypi.org/documentation/hardware/raspberrypi/spi/README.md

keep Raspberry Pi off.

# connect Pomona Clip to x230

disassemble thinkpad:
![https://blog.noq2.net/content/images/corebooting-x230-0001.jpg]
from https://blog.noq2.net/corebooting-thinkpad-x230.html

![https://farm9.static.flickr.com/8584/28653973936_9cffb2a34e.jpg]
from: https://trmm.net/Installing_Heads

![https://farm8.static.flickr.com/7667/28608155181_fa4a2bfe45.jpg]
from: https://trmm.net/Installing_Heads

Flip up the retainer and pull blue tab

inspect the type of flashchip on the motherboard, the x230 should have a Marconix MX25L3206E (where BIOS is) and MX25L6406E (where ME is).

we are interested in the MX25L3206E, which is "above" the other chip, closer to the screen.

ground is lower-left if you are facing the x230.

[image]

Connect clip.

turn on Raspberry Pi.

# get power supply right for Rspberry P and chip

current strategy:
use Wake-on-LAN:
* https://www.bios-mods.com/forum/Thread-REQUEST-Lenovo-Thinkpad-X230-Whitelist-removal?pid=91134#pid91134
* https://www.bios-mods.com/forum/Thread-REQUEST-Lenovo-Thinkpad-X230-Whitelist-removal?pid=91787#pid91787

[power RPi through to-be-flashed x230](https://www.bios-mods.com/forum/Thread-Thinkpad-X230-Can-t-read-BIOS-CHIP-using-Raspberry-PI-and-8pin-CLIP?pid=104417#pid104417)

alternative ([not recommended by experts](https://www.coreboot.org/pipermail/coreboot/2016-December/082592.html)):
power -> Raspberry Pi -> chip => not working, as chip draws too much power from Raspberry Pi

# backup existing BIOS

Check that it can be read successfully. If you cannot read the chip and receive an error similar to "no EEPROM Detected" or "0x0 Chip detected" then you may want to try powering off your PI, and switching the two pins which are connected to the IO ports.

`sudo? ./flashrom -c "MX25L3206E/MX25L3208E" -p linux_spi:dev=/dev/spidev0.0 -r test.rom`

Next, check the md5sum of the dump:
`md5sum test.rom`

Run the flashrom command again to make a second dump. Then, check the md5sum of the second dump.

If the md5sums match after three tries, flashrom has managed to read the flashchip precisely (but not always accurately). You may try and flash Heads now.

# Flashing Heads on an x230
`sudo apt-get install pv minicom`

https://trmm.net/Installing_Heads

...

--------------------------

# parking lot

Hardware:
* Pomona 8-SOIC clip
* wires
* Teensy 3.2
* soldering iron
* x230

# Setting up the SPI programmer

1. Qubes OS (this documentation uses 3.2)
2. create dedicated Debian-8 `flashing` qube (appvm) (dedicated because we will install software not in the debian repos)
3. install arduino IDE: follow [teensyduino installation steps](https://www.pjrc.com/teensy/td_download.html)
  1. download [arduino 64bit Linux version](http://www.arduino.cc/en/Main/Software)
  2. extract the files with `tar -xf arduino-{version number}-linux64.tar.xz`
  3. install `./install.sh`
  4. download [teensyduino x86 64bit](https://www.pjrc.com/teensy/td_download.html)
  5. run teensyduino installer `./TeensyduinoInstall.linux64`
    - select location where you installed arduino
    - install all libraries (in future probably only need to install spiflash)
4. (unclear if necessary) set up udev rules to give non-root users permission to use the Teensy device: `sudo cp 49-teensy.rules /etc/udev/rules.d/`
5. use [USB passthrough](https://www.qubes-os.org/doc/usb/#attaching-a-single-usb-device-to-a-qube-usb-passthrough) to attach the teensy to your dedicated `flashing` qube.
  1. run `qvm-usb` to find the device number for your teensy
  2. attach the teensy to your `flashing` qube: `qvm-usb -a flashing sys-usb:#-#` where `#` is the correct device numbers you found in `qvm-usb`
6. set-up arduino IDE
  1.  run `./arduino`. the first time you run `arduino` it may ask you add yourself to the "dialout" group to be able to upload code to an Arduino microcontroller over the USB port.
  2. select Teensy 3.2 under `Tools > Board > Teensy 3.2 / 3.1`
7. download the [SPI Flash reader](https://bitbucket.org/hudson/spiflash/downloads) for the Teensy 3.2 by [Trammel Hudson](https://trmm.net/SPI_flash)
8. unzip if necessary, ensure all files are in a folder called `spiflash`
9. open spiflash.ino with arduino IDE (`File > Open...`)
10. run Verify
11. run Upload
  - if you get the error `Teensy did not respond to a USB-based request to automatically reboot`, running `user@dom0$ qvm-usb -a flashing sys-usb:#-#` seems to reboot the Teensy. the program button on the teensy doesn't seem to be acknowledged by the Arduino IDE.

# Connect Pomona 8-SOIC clip to Teensy

resources:
* https://trmm.net/SPI_flash#Pinout
* https://www.pjrc.com/teensy/pinout.html (3.2 section)
* https://docs.google.com/spreadsheets/d/1LSi0c17iqtvpKuNSYksMG306_FpWdJcniSRR6aGNNYQ/edit#gid=95008987

alternative is to use [Raspberry Pi](https://www.flashrom.org/RaspberryPi) or [BeagleBone Black](https://www.coreboot.org/BeagleBone_Black_-_screwdriver) instead, which seem better documented.

# Building Heads not in F23

encountering errors doing with Debian 8 template. will try Fedora 24 next and then Fedora 23 ([known to work](https://github.com/osresearch/heads/issues/33#issuecomment-249731810)).

in dedicated Fedora 24 `build-heads` qube:

1. increase size of qube to `4096 MB`
2. `sudo dnf install @development-tools bison clang flex m4 zlib zlib-devel`
3. [Download Heads](https://github.com/osresearch/heads)
  - unzip if necessary
4. build Heads
  - run `make` in heads folder

F24 error: `bzImage too big`, likely [this issue](https://github.com/osresearch/heads/issues/33), [this patch may work](https://github.com/osresearch/heads/issues/33#issuecomment-249731810)
