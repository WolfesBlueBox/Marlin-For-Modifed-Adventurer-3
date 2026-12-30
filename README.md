
**Marlin configs for your modified adventurer 3 pro with BTT SKR 3 v3 mini mainboard.**

**These configs are in very much a "Prototype" state and are actively being worked on.** Anything used from here is used at your own risk.
This is intended for the Flashforge Adventurer 3 machine with a BTT SKR 3 V3 Mini Mainboard.

It may also work with the ADV 3 lite, bresser rex, monoprice voxel, but has not been tested.
There will be multiple folders, please check your hardware to the right config before flashing.

WB_SBE_DEC2026
Current Features: (DEC 2026)
base marlin config includes:
- manual bed leveling
- sensorless homing for x and y, original endstop for z
- functioning fans 
- Stock bowden extruder (esteps confirmed as correct) 
- Sensorless homing for x and y
- Play music with m300 (midi to m300)
- custom boot screen + machine name, editable.
Tested Build Compile With December 2026 Bugfix 2.1.x (links below), Visual Studio Code (IDE), Marlin auto builder. Build with xFer environment.
Enable, Disable and test features, using gcodes through either octoprint terminal or pronterface via terminal.

When tested, this configuration printed stably for about 20 mins before "clogging". BMG Clone Extruder may function better, as it's adjustable.
TAKE CARE OF CLEARANCE for homing z, and the edges of your bed on the downdraft toolhead. collision areas still need to be set.

Current Hardware:
- original extruder, bed, etc.
- Downdraft Toolhead (4010) https://github.com/VoronDesign/voron-downdraft
- modified pug mount for strain relief.
- (xol mounting pattern) adapters likely to be uploaded here: https://www.thingiverse.com/thing:7346568
- TZ V6 (currently needs a 1.8mm spacer to run the v6 nozzle with downdraft) 104NT-4-R025H42G thermistor.
- BTT SKR 3 V3 mini
- Original CR10 Screen (same as ender 3 2018)
- Original delta, 150 24v power supply.
- self closing wrap for car wire harnesses.

### Development Branches

Version|File Tree|Download|Notes
---|---|---|---
bugfix-2.1.x|([Browse](//github.com/MarlinFirmware/Configurations/tree/bugfix-2.1.x))|([Download ZIP](//github.com/MarlinFirmware/Configurations/archive/bugfix-2.1.x.zip))|Contains unpublished features under development.

**Looking for something more finished?** or something that reuses as much original parts as humanely possible? **Check out the klipperventurer project instead.** (big thanks also to the devs and other community members over there too. very friendly and super helpful.) -> here : https://gitlab.com/synthread/proj/Klippventurer


Current Hardware:
- original extruder, bed, etc.
- Downdraft Toolhead (4010) https://github.com/VoronDesign/voron-downdraft
- modified pug mount for strain relief.
- (xol mounting pattern) adapters likely to be uploaded here: https://www.thingiverse.com/thing:7346568
- TZ V6 (currently needs a 1.8mm spacer to run the v6 nozzle with downdraft)
- BTT SKR 3 V3 mini
- Original CR10 Screen (same as ender 3 2018)
- Original delta, 150 24v power supply.
- self closing wrap for car wire harnesses + zipties (reusable)

Future:
- klicky with Servo (WIP) https://www.thingiverse.com/thing:7356880 (or another probe)
- filament sensor (enabled in the firmware but off by default)
- heated bed, maybe with breakout board.
- toolhead board / direct drive?
- sd card extender to where the usb port was.
- maybe input shaping.
- more speed.
- LED's / neopixels.
- better strain relief.
- Orcaslicer config.
- mount for logitech c270 through existing hole. (Pro version)
- Parts remodelled in CAD, everything is very rough atm, as a wip.
- compiled config alongside these. (with various stages)
- motor tuning.
- Build guide / preflight checklist (no promises)

List of cool mods by various people (that do not require firmware upgrade)
- X belt tensioner (hotend). 15mm m3 Bolt and a nut. https://www.thingiverse.com/thing:2137762
- Tush Ft spool holder for larger spools https://www.thingiverse.com/thing:3809048
- for more airflow, larger feet https://www.thingiverse.com/thing:7169748 as most of the noise come from the chamber fan (up the top) and the electronics fan (underneath)
- jig for soldering neopixels https://www.printables.com/model/600437-magnetic-neopixel-soldering-jig|
- Original Hotend Mount. https://www.thingiverse.com/thing:4865802 the original pushfitting is tightly glue into it.
- Y Belt tensioner (bed) https://www.printables.com/model/1515655-flashforge-adventurer-3-y-axis-bed-idler-tensioner
- for cable management with carbody doublesided tape: https://www.printables.com/model/359285-klamma-locking-cable-clip
- Modified bar for downdraft strain relief: 


List of Cool Mods by various people (needs a different firmware)
- Probe, Revo Nozzle, Printhead, Mainboard Mount, Screen Faceplate, more complex breakout board https://www.printables.com/model/437968-flashforge-adventurer-3-klipper-revo-6-abl-btt-skr
- (working with klipper), touchscreen mount. https://makerworld.com/en/models/1788455-adv3-display-to-cyd-adapter#profileId-1905846

more to be added as project progresses further....

Notes:
- Dragon Burner can reuse the original Adv3 hotend fan.
- Original breakout board may work with modification for JST-XH connectors
- x/ y and z axis use brass bushings, 6mm ID.
