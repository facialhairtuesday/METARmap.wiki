These instructions will get you from a blank SD card to a running METARmap.  

_This is "Raspberry Pi 101" stuff, because I know how frustrating it can be to find all of this info.  I'm not a programmer, so it took me a while to figure all of this out in the first place.  I'm also sure that there are better ways to do this, but this worked for me.  If you already know what you're doing with a Raspberry Pi, most of this won't be necessary for you._ 

__All code to type in is in _italics_.  You'll need to hit ENTER after every line of code to execute it (obviously....?)__

### Install Raspbian Lite on SD Card ###

1. Insert your MicroSD card into your computer.
2. Download [Raspbian Lite](https://www.raspberrypi.org/downloads/raspbian/) from the Raspberry Pi website.
3. Download [Etcher](https://etcher.io/) and install on your computer.  Run when it's installed.
4. Select the zip file of the Raspbian Lite download, select the MicroSD Card, and flash to the card with Etcher.
5. Follow the steps [here](https://learn.adafruit.com/raspberry-pi-zero-creation/text-file-editing) to setup the RPi to connect to your wireless network.
6. Move the SD card to the RPi, plug in the RPi, and check to see if the LED turns on.  In a minute or two, check to make sure the RPi is connected to the internet.  On your computer, go into the terminal and type _ping raspberrypi_. If the RPi is connected, you should see an IP address pop up from your local network (192....)

### SSH Into Raspberry Pi ###
1. Download and install [PuTTy](http://www.putty.org/)
2. Under "Host Name or IP Address", type in _raspberrypi_ or the IP address from the ping and click "Open"
3. A terminal window will open and you should connect to your RPi.  The default user name is _pi_, and the password is _raspberry_.  When you're typing in the password, the characters will not show up on the screen, just type it in and hit enter.
__Everything below here is done in the SSH window/on the RPi__
4. Run a system update with the following code:
    * _sudo apt-get update_
    * _sudo apt-get upgrade_
5. If you are so inclined, change the password on your raspberry pi in the Configuration Tool.  Type in _sudo raspi- config_ and use the "Change User Password" option.
6. Enable SPI and I2C.  Scroll down to "Interfacing Options", then scroll down to "SPI".  Arrow over to "Yes" and hit _ENTER_.  Do the same for I2C. 


### Compile and Install rpi_ws281x Library ###
1. Follow the instructions [here](https://learn.adafruit.com/neopixels-on-raspberry-pi/software) to install the library.  You can check to make sure everything is working correctly after you get everything wired up using this library.

### Download the METARmap code ###
1. Type _cd_ and hit _ENTER_ to take you back to the root directory of the Pi.
2. Type in _git clone https://github.com/facialhairtuesday/METARmap.git_ and hit enter.  This will automatically download the METARmap code onto your RPi.

### Set to auto start ###
If you want, you can set your RPi to automatically run the METARmap code on startup, so that you don't have to SSH in to start the program every time.  To do so:
1. Type in _sudo nano /etc/profile_ and hit ENTER.
2. Scroll to the bottom and add the following line: _sudo python /home/pi/METARmap/metarmap.py_
3. Hit "Ctrl+x" to exit, then "Y", followed by enter twice.


http://www.raspberrypi-spy.co.uk/2015/02/how-to-autorun-a-python-script-on-raspberry-pi-boot/

