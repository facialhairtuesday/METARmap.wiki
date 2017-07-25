* Make sure SSH connection to Raspberry Pi is still active.  Type _dir_ and hit "Enter".  This will give you a list of the files on your Raspberry Pi.  You should see a file named "metarmap.py".  This means that the METARmap code has successfully loaded onto your Raspberry Pi.
* Type _nano metarmap.py_ and hit enter.  This will load the text of METARmap code.  Use arrow keys to navigate.  Mouse scrolling, etc. will not work.
* The very top section of code, labeled __"CODE TO CUSTOMIZE YOUR METARMAP"__ contains three sections
    * Airport List
    * Brightness Setting Code
    * Update Frequency

#### Airport List ####
This is the list of airports that you will be including in your METARmap.  It is important that you ensure that the airports you use actually broadcast a METAR.  Check the airports you want to use [here](https://www.aviationweather.gov/metar?gis=off).  If the website returns _"No METAR found for ----"_ then do NOT include it in your airport list.
* Under "Airport List", delete the airport codes inside the brackets (["KBOS, "KBED", etc...]).
* Replace with the airports you want to use in your METARmap.
    * The number of airports in your list must equal the number of LEDs used in your METARmap.
    * Each airport ICAO code (K---) should be inside quotes ("K---") and separated by a comma.
    * __*NOTE:*__ The airports MUST be in the list in the same order that you will connect the wires to the LEDs.  This will require some planning ahead of time,.

#### Brightness Settings ####
The code is set up to have the LEDs be brighter during the day, and dimmer at night.  All times used are local
* "morning_bright" is the time at which the LEDs will go to their bright setting.  _Default value is 7 (i.e. 0700)_.
* "night_dim" is the time at which the LEDs will go to their dim setting. _Default value is 22 (i.e. 2200)_.
* "bright_fraction" is the fraction of full-brightness for the LEDs during the day.  _The LEDs are VERY bright at full power, so start with the default value (1/2) and change if necessary._
* "dim_fraction" is the fraction of full-brightness for the LEDs at night.  _The default vaule is 1/4, but if it is still too bright, make a smaller fraction._
    * If you would like the LEDs to be off at night, set dim_fraction = 0

#### Update Frequency ####
"time_to_pause" is the time (in seconds) that the program will wait before running again to check for a new METAR.  Given the update frequency of METARs, you do not need to check this constantly.
* The default value (600) will pause for 600 seconds (10 minutes).  Increasing this value will result in a longer pause between checks.  _Minimum value is 600._

#### Saving your Changes ####
* Press _CTRL-X_, then _ENTER_
* Press _SHIFT-Y_, then _ENTER_
* Press _ENTER_