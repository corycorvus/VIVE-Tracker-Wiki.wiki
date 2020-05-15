## SteamVR tracking without HMD

Note: If SteamVR updates it may be necessary to re-enable the default null driver.

### 1. Enable the default null driver

Edit the file "default.vrsettings", change "enable" to "true", save the file.

Default folder: 

    C:\Program Files (x86)\Steam\steamapps\common\SteamVR\drivers\null\resources\settings

**default.vrsettings**

        "enable": true,


### 2. Change SteamVR VR Settings

Edit the file "steamvr.vrsettings", make changes/additions below, save the file.

    C:\Program Files (x86)\Steam\config

**steamvr.vrsettings**

      "requireHmd" : false,
      "forcedDriver" : "null",
      "activateMultipleDrivers" : true,
      "enableHomeApp" : false,


## SteamVR Room Setup without an HMD

### 1. Start SteamVR

### 2. Pair tracker
[Tracker pairing steps](https://github.com/corycorvus/VIVE-Tracker-Wiki/wiki/Usage-Guide#dongle-pairing)

### 3. Switch role - "Held in Hand"
[Switching role steps](https://github.com/corycorvus/VIVE-Tracker-Wiki/wiki/Usage-Guide#switching-roles) 

### 4. Start SteamVR Room Setup

### 5. Connect pogo pins 2+4 
Connect the pogo pins 2+4 (ground + trigger) to activate trigger
Note: use a small piece of wire or a bent paperclip

### 6. Complete Room Setup
