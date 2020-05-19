### Dell Rugged 5420
* nami v80 12739.111.0 -- 80.0.3987.162
* brunch stable Brunch r81 k4.19 stable 20200510
* i5-8350u - Kaby Lake R
* intel 8265/8275 WIFI
* Sunrise Point-LP USB 3.0 xHCI
* Samsung Electronics Co Ltd NVMe SSD Controller SM981/PM981
* Dual Graphics - AMD Radeon RX540 + Intel UHD Graphics 620
    * BOTH seem to load drivers checked with lsmod 
    * I haven't done any testing to see if it's a good idea to enable discrete graphics.
    * _issues_: unable to use GPU enabled Crostini -- electron apps simply show a blank screen and most apps flicker

### _notes_
* crostini, playstore, *everything* works like a dream.  The only issue is I am unable to directly download recovery images from the different channels.  stable, beta, and dev mode have no effect (though that's probably for the best for now, since v80 works GREAT)
* **nami** and **fizz** boards are based on the same U series Kaby Lake R processors used in MANY consumer laptops (including mine).
* _fizz_ works well, but the function keys are not properly configured for a laptop and will not control screen brightness among other features.  Beyond that I noticed no difference in the builds
* _rammus_ has been suggest to work, but it's i5-8200y based.  These are Amber Lake Y series, which essentially replaced the m3, m5, etc series brands.  I haven't tried this build, but I've heard second hand that it works well.