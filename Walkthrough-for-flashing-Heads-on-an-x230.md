Hardware:
* Raspberry Pi 3 Model B
  * micro-USB cable for powering the Raspberry Pi
  * USB keyboard
  * USB mouse
  * HDMI cable + monitor
* female-to-female jumper wires
* Pomona 8-SOIC chip clip
* Thinkpad x230
  * power cable
* ethernet cable
* device with live ethernet port

# Building Heads

in dedicated Fedora 23 `heads` qube:

1. increase size of qube to `5120 MB`
2. `sudo dnf install @development-tools bison clang flex m4 zlib zlib-devel perl-Digest perl-Digest-MD5 patch`
3. [Download Heads](https://github.com/osresearch/heads)
  - unzip if necessary
5. build Heads
  - run `make` in heads folder
6. `x230.rom` created 

If your build runs into errors of the file being too large, edit the makefile following [this comment](https://github.com/osresearch/heads/issues/33#issuecomment-249731810)
 - comment out the line `initrd_bins += initrd/bin/dmsetup` so: `#initrd_bins += initrd/bin/dmsetup`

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

Looking at the Raspberry Pi with USB ports facing you/down, the expansion headers are on your upper right of the board. Counting the header numbers goes Left-to-Right, then Up-to-Down. So:

|left|right
|---|---
| 1 | 2
| 3 | 4
| 5 | 6
etc.

Following the [Raspberry Pi SPI header instructions](https://www.flashrom.org/RaspberryPi#Connecting_the_flash_chip), connect the jumper wires to the following headers: 19, 21, 23, 24, 25.

Now looking at the Pomona 8-SOIC clip, these wires will go:

| left | right
|---|---
| 19 | 25
| 23 | empty
| empty | 21
| empty | 24

# prepare x230 and expose BIOS chip

Before disassembling the x230, we can go into the BIOS to enable a few options we need. We can do this after disasssmblying the x230 as well.

In the x230, go into BIOS (enter on boot, then F1) and go to:
* Network > enable Wake on LAN (Ethernet LAN Option ROM can stay disabled)
* (optional) USB > Always on USB Charge in Off Mode (to power RPi -- this did not work for me but you can try)

Now unplug the x230, remove the battery, and disassemble the thinkpad:

![](https://blog.noq2.net/content/images/corebooting-x230-0001.jpg)
* from https://blog.noq2.net/corebooting-thinkpad-x230.html

![](https://farm9.static.flickr.com/8584/28653973936_9cffb2a34e.jpg)
* from: https://trmm.net/Installing_Heads

![](https://farm8.static.flickr.com/7667/28608155181_fa4a2bfe45.jpg)
* from: https://trmm.net/Installing_Heads

Flip up the retainer and pull blue tab.

Inspect the type of flashchip on the motherboard, the x230 should have a Marconix MX25L3206E (where BIOS is) and MX25L6406E (where ME is).

we are interested in the MX25L3206E, which is "above" the other chip, closer to the screen. It should look like the following:

![](https://i.imgsafe.org/3d5e8d7d20.png)

![](https://i.imgsafe.org/3d5f36f6d9.png)

* from [page 7](http://www.zlgmcu.com/mxic/pdf/NOR_Flash_c/MX25L3206E_DS_EN.pdf) 

# connect Pomona clip to MX25L3206E chip

Using a magnified glass or the aid of your cellphone "torch/flashlight", confirm the dot on the chip is away from the screen closer to you on your x230. This means ground (GND) is the upper-right connection if you are facing the x230, so the diagram above should be rotated 180 degrees to accurately represent your perspective of the chip).

Attach the Pomona clip to the MX25L3206E chip, with GND to the upper-right.

| left | right
|---|---
| SI/SIO0  | GND
| SCLK | empty
| empty | SO/SIO1
| empty | CS#

which is:

| left | right
|---|---
| 19 | 25
| 23 | empty
| empty | 21
| empty | 24

# set up appropriate power for Raspberry Pi and x230 board for chip

You should have already gone into the x230 BIOS to enable Wake on LAN. With the x230 battery removed, plug in AC power and connect the x230 to a live ethernet connection via the ethernet cable. "live" just means that the computer (or wall socket) it is connected to is on. The green RJ45 (ethernet) light should turn on, signaling that the board is powered. The computer itself should remain off (no BIOS screen, etc).

While it is [recommended](https://www.bios-mods.com/forum/Thread-Thinkpad-X230-Can-t-read-BIOS-CHIP-using-Raspberry-PI-and-8pin-CLIP?pid=104417#pid104417) to power the Raspberry Pi through to-be-flashed x230, I was unable to do so (the Raspberry Pi did not turn on). I was able to power the Raspberry Pi by connecting it to a wall outlet via the micro-USB cable. You should test out powering the RPi with the Pomona Clip detached from the x230, so that you are just booting the RPi, and you can see whether or not it is receiving adequate power. If on boot there is a yellow lightning bolt in the upper right corner that means that your RPi is not receiving enough power -- try a different (shorter) micro-USB cable, try a wall outlet rather than plugging it into a computer.

Wake-on-LAN is the preferred method to power the board that the chip is on, the alternative is powering the board from the Raspberry Pi itself, this is [not recommended by experts](https://www.coreboot.org/pipermail/coreboot/2016-December/082592.html). 

from:
* https://www.bios-mods.com/forum/Thread-REQUEST-Lenovo-Thinkpad-X230-Whitelist-removal?pid=91134#pid91134
* https://www.bios-mods.com/forum/Thread-REQUEST-Lenovo-Thinkpad-X230-Whitelist-removal?pid=91787#pid91787

# backup existing BIOS

Check that it can be read successfully. If you cannot read the chip and receive an error similar to "no EEPROM Detected" or "0x0 Chip detected" then you may want to ensure you Raspberry Pi has adequate power (the flashing yellow lightning bolt in the upper-right means it is not being provided sufficient power). You can try switching the two pins 19 and 21.

`./flashrom -c "MX25L3206E/MX25L3208E" -p linux_spi:dev=/dev/spidev0.0 -r backup1.rom`

Run the flashrom command again to make a second dump:

`./flashrom -c "MX25L3206E/MX25L3208E" -p linux_spi:dev=/dev/spidev0.0 -r backup2.rom`

Now run diff to see if they match:

`diff backup1.rom backup2.rom`

If you receive no output, that means that they match. Alternatively, you can take `sha1sum` of `md5sum` of the two files to see if they match:

`sha1sum backup1.rom`
`sha1sum backup2.rom`

You may try and flash Heads now.

# Flashing Heads on an x230

`./flashrom -c "MX25L3206E/MX25L3208E" -p linux_spi:dev=/dev/spidev0.0 -w /path/to/x230.rom`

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

--------------

* https://www.coreboot.org/Board:lenovo/x230#Flashing
* http://elinux.org/RPi_Low-level_peripherals#Model_A.2B.2C_B.2B_and_B2
* https://www.bios-mods.com/forum/Thread-Thinkpad-X230-Can-t-read-BIOS-CHIP-using-Raspberry-PI-and-8pin-CLIP

* WP and HOLD should go to 3.3V? - https://www.bios-mods.com/forum/Thread-Thinkpad-X230-Can-t-read-BIOS-CHIP-using-Raspberry-PI-and-8pin-CLIP
* https://www.bios-mods.com/forum/Thread-REQUEST-Lenovo-Thinkpad-X230-Whitelist-removal?pid=91787#pid91787
* https://www.raspberrypi.org/documentation/hardware/raspberrypi/spi/README.md