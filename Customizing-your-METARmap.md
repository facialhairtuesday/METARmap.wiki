* Make sure SSH connection to Raspberry Pi is still active.  Type _dir_ and hit "Enter".  This will give you a list of the files on your Raspberry Pi.  You should see a file named "metarmap.py"
* Type _nano metarmap.py_ and hit enter.  This will load the text of METARmap code.  Use arrow keys to navigate.  Mouse scrolling, etc. will not work.
* The very top section of code, labeled __"CODE TO CUSTOMIZE YOUR METARMAP"__ contains two sections
    * Airport List
    * Brightness Setting Code

#### Airport List ####
This is the list of airports that you will be including in your METARmap.  It is important that you ensure that the airports you use actually broadcast a METAR.  Check the airports you want to use [here](https://www.aviationweather.gov/metar?gis=off).  If the website returns _"No METAR found for ----"_ then do NOT include it in your airport list.
* Under "Airport List", delete the airport codes inside the brackets (["KBOS, "KBED", etc...]).
* Replace with your airports.  Each airport ICAO code (K---) should be inside quotes ("K---") and separated by a comma.  __*NOTE:*__ The airports MUST be in the list in the same order that you will connect the wires to the LEDs.  This will require some planning ahead of time,.

#### Brightness Settings ####
* The code is set up to have the LEDs be brighter during the day, and dimmer at night.  The "morning_bright" value is the time at which the LEDs will go to their bright setting.  _Default value is 7 (i.e. 0700)_.  The "night_dim" value is the time at which the LEDs will go to their dim setting. _Default value is 22 (i.e. 2200)_.  All times are local.