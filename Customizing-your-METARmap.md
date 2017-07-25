* Make sure SSH connection to Raspberry Pi is still active.  Type _dir_ and hit "Enter".  This will give you a list of the files on your Raspberry Pi.  You should see a file named "metarmap.py"
* Type _nano metarmap.py_ and hit enter.  This will load the text of METARmap code.  Use arrow keys to navigate.  Mouse scrolling, etc. will not work.
* The very top section of code, labeled __"CODE TO CUSTOMIZE YOUR METARMAP"__ contains two sections
    * Airport List
    * Brightness Setting Code
* Under "Airport List", delete the airport codes inside the brackets (["KBOS, "KBED", etc...]).  Replace with your airports.  Each airport ICAO code (K---) should be inside quotes ("K---") and separated by a comma. __ _NOTE _ __