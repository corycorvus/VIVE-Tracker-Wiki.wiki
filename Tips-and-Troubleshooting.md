![VIVE Tracker 2018](https://user-images.githubusercontent.com/3579516/81639513-ff10e780-93d0-11ea-97f5-fd2e49693c2d.png)


## Tracking Tips
* Update firmware
* Space out receiver dongles to prevent interference
* Add base stations (Up to 4 total with Base Station version 2.0) to prevent tracking occlusion
* Use a good dedicated USB controller or external powered USB hub for solving bandwidth issues and clean USB power supply issues
* Remove or cover reflective surfaces (glass, mirrors, TVs, screens, framed pictures, laminate flooring)
* Reduce IR interference sources (direct sunlight, Leap Motion, Kinect, etc.)
* Reduce magnetic interference (no strong magnets or metal near trackers, see Developer Guidelines)
* Disable nearby 2.4Ghz WiFi (or switch to 5Ghz) to prevent channel interference
* Disable nearby bluetooth devices (2.4 to 2.4835 GHz)
* SteamVR Settings --> Startup / Shutdown --> set "Turn off controllers after" to "Never", and set "Turn off controllers when exiting SteamVR" to "Off"
* Upgrade computer if having CPU/GPU performance issues
* Do not use the "VIVE Tracker Role Changer" exe tool (Deprecated)
* Create a SteamVR System Report and check the logs for advanced troubleshooting


## SteamVR Base Stations
* [Clean base stations](https://www.vive.com/us/support/vive-pro/category_howto/cleaning-the-base-stations.html)
* Securely mount base stations
* All base stations have green light
* [Valve SteamVR Base Station FAQ](https://support.steampowered.com/kb_article.php?ref=7897-DHKB-9990)


## Tracker doesn't power on
* Connect it to your computer using the supplied USB cable
* Reset VIVE Tracker (press and hold the Power button for 10 seconds)


## Tracker doesn't pair
* Start SteamVR (Vive controllers off and unplugged)
* Connect the tracker dongle to the PC
* Put the tracker in pairing mode (press and hold the Power button until blinking)
* Select Devices>Pair Controller in the SteamVR settings
* Tracker status light turns green when it is paired

## Wireless pairing tips
* Ensure you have connected a USB dongle for each tracker
* Disable nearby bluetooth devices
* Place tracker within line of sight or near dongle


## How to tell if tracking
* SteamVR Tracker Icon ![Tracker Icon](https://user-images.githubusercontent.com/3579516/81639386-a4778b80-93d0-11ea-9a6f-4697a7cafdec.png) Solid = Tracking
* SteamVR Tracker Icon ![Tracker Icon](https://user-images.githubusercontent.com/3579516/81639386-a4778b80-93d0-11ea-9a6f-4697a7cafdec.png) Flashing = Searching / Tracking Lost
* SteamVR Tracker Icon ![Tracker Icon](https://user-images.githubusercontent.com/3579516/81639386-a4778b80-93d0-11ea-9a6f-4697a7cafdec.png) Outline = Tracking Standby

_Tracking_

![SteamVR Tracker Tracking_v0](https://user-images.githubusercontent.com/3579516/81875069-4b286d00-9534-11ea-9b93-e6ad687fc446.PNG)

_Standby_

![SteamVR Tracker Tracking Standby](https://user-images.githubusercontent.com/3579516/81876083-b6733e80-9536-11ea-824f-b0add119133b.PNG)

## Tracker drifts
* See Tracking Tips
* Check SteamVR report logs


## Base Station light blinking red
* Hardware failure. Contact HTC Support for RMA.

## Unpair all SteamVR devices
1. On the PC, browse to C:\Program Files(x86)\Steam\steamapps\common\SteamVR\tools\lighthouse\bin\win32
2. Run exe
3. Type "unpairall" in the console window and then hit enter.
4. Once finished, the console window will display two identifiers as confirmation.
5. Close the console and restart SteamVR.

