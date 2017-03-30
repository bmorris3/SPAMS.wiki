Welcome to the SPAMS wiki!

### Quick Links
* [ARCSAT observing manual](http://users.apo.nmsu.edu/~jwhueh/arcsat/userdoc/ARCSATUserDocumentation.pdf)
* [ARCSAT observing schedule](http://www.apo.nmsu.edu/Telescopes/ARCSAT/ObsSchedules/index.html)
* [Nightlog form](http://www.apo.nmsu.edu/Telescopes/ARCSAT/ObservingAids/ARCSATnightlog.html)
* [Current weather status](http://weather.apo.nmsu.edu/cgi-bin/weather.py)
* [Weather predictions](http://weather.apo.nmsu.edu)
* [Infrared sky cam](http://irsc.apo.nmsu.edu), [optical sky cam](http://users.apo.nmsu.edu/~jwhueh/CloudCamera/live.html)
* [Instant finder charts via Aladin Lite](http://aladin.u-strasbg.fr/AladinLite/)

### Software
* [TUI](http://www.apo.nmsu.edu/35m_operations/TUI-images/)
* [DS9](http://ds9.si.edu/site/Download.html)
* [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) (Windows users only)


### Observing procedure
* Open TUI
    * Sign in with username=`your name`, Program ID=`AS05`
    * Say hi to the observing specialists
* Open your SSH tunnel
    * Run this in a terminal: `ssh -L 1234:arcsat-tcs.apo.nmsu.edu:80 uwobserver@arcgateway.apo.nmsu.edu uwobserver@arcgateway.apo.nmsu.edu`. You'll be prompted for the password which changes each quarter - capitalization matters.
    * Open `http://localhost:1234` in your web browser
    * Sign in with username=`AS05` and the same password as for TUI.
* Create an observing log
    * Create a copy of the [observing log template](https://drive.google.com/drive/folders/0B_yybPHKj2LVbnhWSjB2dUNvTlk?usp=sharing), and fill it in for the target you're observing
* Starting the observations
    * Get permission from the observing specialist over TUI to begin using ARCSAT
    * Take dome flats, and darks of the same exposure lengths
    * Open the shutter, watch the telescope on the webcam to double check that this is working properly
    * Take a `Single Image` of the target to ensure that the telescope is pointing properly at the target
    * Run the observing script for that target
    * Check the maximum counts on the target star every ~few minutes
* Ending the observations
    * Close the shutter
    * Take darks of the same exposure durations as the observations of the target star
    * Fill out the [nightlog](http://www.apo.nmsu.edu/Telescopes/ARCSAT/ObservingAids/ARCSATnightlog.html)
    * Say goodnight to the observing specialist over TUI, make it clear that you're done with ARCSAT.