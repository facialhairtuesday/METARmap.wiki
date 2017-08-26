This is all of the parts you'll need to build a METARmap.  Equivalent parts can be substituted as desired.  All components on the control board are through-hole mounted for ease of assembly, with the exception of one SMD Capacitor (it was a late addition to the board, and it was easier to throw on this way...)


### Control Board and Electronics ###
* Internet connected Raspberry Pi and microSD Card.  [RPi Zero W](https://octopart.com/search?q=raspberry%20pi%203400) works perfectly.
* NeoPixel LEDs.  [Breadboard Friendly NeoPixels](https://www.adafruit.com/product/1558) are easy to work with, but any variety will work.  You will need as many NeoPixels as airports you are going to indicate on your METARmap.  Get extras just in case.
* 5V Power Supply.  Each NeoPixel can pull 60mA at maximum brightness.  You will never use them in this manner, so ~30mA per NeoPixel is a safe assumption.  Your power requirements will depend on how many NeoPixels you are powering.  A [5V 4A Switching Power Supply](https://www.adafruit.com/product/1466) will provide plenty of power unless you're using a LOT of NeoPixels.
* [Control Board](https://oshpark.com/shared_projects/jxg1QI8j) to connect everything and drive the NeoPixels. This can also just be wired up using a solderless breadboard, or you can solder your own using perf board, but I wanted to play with designing my first PCB too.

#### Parts for the board ####
* 1x [74AHCT125 Quad Level-Shifter](https://www.adafruit.com/product/1787)
* 1x [DC Barrel Jack](https://octopart.com/search?q=PJ-102ah). Make sure the center pin matches the power supply you get.
* 1x [1000uF 6.3V Capacitor](https://octopart.com/search?q=NRSS102M6.3V8X11.5F).
* 1x [3-position Screw Terminal](https://octopart.com/search?q=282834-3) or [3x1 Right Angle Pin Header](https://octopart.com/search?q=MTSW-103-07-T-S-130-RA).
* 1x [2X20 Straight Female Socket Strip](https://octopart.com/search?q=76342-320LF). May be included with your RPi
* 1x [2x20 Straight Male Pin Header](https://octopart.com/search?q=PREC020DAAN-RC). May be included with your RPi.
* 1x [0.1uF 10V 1206 SMD Ceramic Capacitor](https://octopart.com/vj1206y104jxqcw1bc-vishay-44722639)

### Paper Goods ###
* Aviation Chart.  [VFR Sectional](https://www.sportys.com/pilotshop/vfr-sectional-chart.html) or [TAC chart](https://www.sportys.com/pilotshop/vfr-terminal-area-chart.html) work well.
* Full-size download of Aviation Chart.  [VFR Charts from FAA](https://www.faa.gov/air_traffic/flight_info/aeronav/digital_products/vfr/)

### Wood ###
* Wood to build a picture Frame and/or Box to mount all of the components