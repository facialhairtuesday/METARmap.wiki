### NeoPixels ###
NeoPixels allow for a very large number of LEDs to be driven by a single GPIO pin on the Raspberry Pi.  When you are connecting to the NeoPixels, ensure that the order matches the airport list in your code.

If you're not going to use the METARmap control board, follow the steps shown [here](https://learn.adafruit.com/neopixels-on-raspberry-pi/wiring) for wiring of your METARmap.  You want the first section, labeled __*Level-converter Chip Wiring*__.  When you are connecting to the NeoPixels.

If you are using the control board, You only need to connect wires from the control board to the first NeoPixel, and then between the NeoPixels.

On the right side of the board (in the area marked J4), you will have either a 3-pin header or a 3-position screw terminal block.  The top position as shown in the picture below is for your +5V wire, the middle position is for your GND wire, and the bottom position is for your signal wire.

![Unpopulated METARmap Control Board](https://644db4de3505c40a0444-327723bce298e3ff5813fb42baeefbaa.ssl.cf1.rackcdn.com/f1b857f0261820cb584b78f6fa67e738.png)

On the NeoPixel, there is an "In" side (In, on the left) and an "Out" side (O, on the right).  You connect the signal/PWR/GND wires from your board to the "In" side of the first NeoPixel, and then you run wires from the "Out" side to the "In" side of the next NeoPixel in the chain (and so on until you've connected all of your LEDs).  The NeoPixel breadboards are well labeled to help prevent confusion.  Connect them in the order of the airports in the code (you may need to do some planning ahead of time to prevent spaghetti wiring syndrome)

![NeoPixel Breadboard](https://cdn-shop.adafruit.com/970x728/1312-01.jpg)
