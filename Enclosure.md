# Enclosure
In this section, you will find all the 3D files and instructions for manufacturing the speaker enclosure.

## Design
The first step of the design process is driver selection, which is detailed in the [driver section](https://github.com/fablab-sion/Boombox/wiki/loudspeaker).

### Volume and port
By entering the driver's parameters into simulation software like WinISD, you can determine the optimal enclosure volume and configuration (sealed vs. ported).

In order to work locally, install WinISD on your computer
* on Windows, download the executable from https://www.linearteam.org/
* on Linux (and Mac OS) one can use [Wine](https://github.com/fablab-sion/Boombox/wiki/Wine)

[WINISD for beginners](https://www.youtube.com/watch?v=yZNeYBYGRKk) provides a nice tutoprial as to its usage.

*In addition the driver WinISD files can be found there.*

If one prefers to work online, on can make use of [Speaker Box Lite](https://speakerboxlite.com/).
Here a [SpeakerBoxLite YouTube Tutorial](https://www.youtube.com/watch?v=aXbO6malOkE)

## Tested Variants 
|Unit ID|Tier Name|Battery|Port|DSP|DIY Amp|Approx. Cost|
|---|---|---|---|---|---|---|
|00|MINIMALE|N|Y|N|N|150(CHF)|
|01|INTERMÉDIAIRE|N|Y|Y|N|TBD(CHF)|
|02|EXPERTE|Y|X*|X*|Y|TBD(CHF)|

X* = Feasible with modifications: The 3D models must be adjusted for component clearance, and the circuit board requires modification to accept the DAC signal

## Segments break down
* Diffuser: Top sound diffuser and mounting to the driver mount 
* Driver Mount: Main interface for the ND91-8 driver.
* Chamber: The main acoustic volume.
* Port: Bass reflex tube. (If selected)
* Electrical Mounting Plate: Holds the amp, battery, and DSP.
* Lid: Rear cover for the assembly.

