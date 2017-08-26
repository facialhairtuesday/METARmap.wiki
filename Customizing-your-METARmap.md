* Make sure the SSH connection to Raspberry Pi is still active.
    * Type in _cd /home/pi/METARmap_ and hit ENTER
    * Type in _dir_ and hit "Enter".  
This will give you a list of the files on your Raspberry Pi.  You should see a file named "metarmap.py".  This means that the METARmap code has successfully loaded onto your Raspberry Pi.
* Type in _nano metarmap.py_ and hit enter.  This will load the text of METARmap code.  Use arrow keys to navigate.  Mouse scrolling, etc. will not work.
* The very top section of code, labeled __"CODE TO CUSTOMIZE YOUR METARMAP"__ contains the airport list and the brightness time settings

### Airport List ###
This is the list of airports that you will be including in your METARmap.  It is important that you ensure that the airports you use actually broadcast a METAR.  Check the airports you want to use [here](https://www.aviationweather.gov/metar?gis=off).  If the website returns _"No METAR found for ----"_ then do NOT include it in your airport list.
* Under "Airport List", delete the airport codes inside the brackets (["KBOS, "KBED", etc...]).
* Replace with the airports you want to use in your METARmap.
    * The number of airports in your list must equal the number of LEDs used in your METARmap.
    * Each airport ICAO code (K---) should be inside quotes ("K---") and separated by a comma.
    * __*NOTE:*__ The airports MUST be in the list in the same order that you will connect the wires to the LEDs.  This will require some planning ahead of time,.

### Brightness Settings ###
The code is set up to have the LEDs be brighter during the day, and dimmer at night.  All times used are UTC, and it is only the hour.
* "morn" is the local time (hour only) at which the LEDs will go to their bright setting.  _Default value is 7 (i.e. 0700)_.
* "nite" is the local time (hour only) at which the LEDs will go to their dim setting. _Default value is 22 (i.e. 2200)_.
* "timezone" is the timezone adjustment to convert from UTC (Zulu time) to your local time.  Value will be positive if you are ahead of UTC and negative if you are behind UTC.  (i.e. EDT is UTC-4, so timezone will be set to -4)

### Saving your Changes ###
After you have entered your airports and changed the time code (if desired), to save your changes:
* Press _CTRL-X_
* Press _Y_
* Press _ENTER_