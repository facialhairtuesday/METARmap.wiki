# METARmap Parts List: #

### Control Board and Electronics ###
* Internet connected Raspberry Pi.  RPi Zero W works perfectly.
* NeoPixel LEDs.  [Breadboard Friendly NeoPixels](https://www.adafruit.com/product/1558) are easy to work with, but any variety will work.  You will need as many NeoPixels as airports you are going to indicate on your METARmap.  Get extras just in case
* 5V Power Supply.  Each NeoPixel can pull 60mA at maximum brightness.  You will never use them in this manner, so ~30mA per NeoPixel is a safe assumption.  Your power requirements will depend on how many NeoPixels you are powering.  A [5V 4A Switching Power Supply](https://www.adafruit.com/product/1466) will provide plenty of power unless you're using a LOT of NeoPixels. 
* [Control Board]() to connect everything and drive the NeoPixels. *I'm not an electrical engineer, so it's not the most sophisticated board, but it does the job.  If someone can improve it, let me know and I'll update the link.*


### Paper Goods ###
* Aviation Chart.  VFR Sectional or TAC chart work well, but anything is fine.
