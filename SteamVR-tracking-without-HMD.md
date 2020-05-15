  - [SteamVR tracking without HMD](#steamvr-tracking-without-hmd)
    - [1. Enable the default null driver](#1-enable-the-default-null-driver)
    - [2. Change SteamVR VR Settings](#2-change-steamvr-vr-settings)
  - [SteamVR Room Setup without an HMD](#steamvr-room-setup-without-an-hmd)
    - [1. Start SteamVR](#1-start-steamvr)
    - [2. Pair tracker](#2-pair-tracker)
    - [3. Switch role to "Held in Hand"](#3-switch-role-to-held-in-hand)
    - [4. Start SteamVR Room Setup](#4-start-steamvr-room-setup)
    - [5. Connect pogo pins 2+4 ](#5-connect-pogo-pins-24-)
    - [6. Complete Room Setup](#6-complete-room-setup)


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

**steamvr.vrsettings** "steamvr" section

      "requireHmd" : false,
      "forcedDriver" : "null",
      "activateMultipleDrivers" : true,
      "enableHomeApp" : false,


## SteamVR Room Setup without an HMD

### 1. Start SteamVR

### 2. Pair tracker
[Tracker pairing steps](https://github.com/corycorvus/VIVE-Tracker-Wiki/wiki/Usage-Guide#dongle-pairing)

### 3. Switch role to "Held in Hand"
[Switching role steps](https://github.com/corycorvus/VIVE-Tracker-Wiki/wiki/Usage-Guide#switching-roles) 

### 4. Start SteamVR Room Setup

### 5. Connect pogo pins 2+4 
Connect the pogo pins 2+4 (ground + trigger) to activate trigger

Note: Use a small piece of wire or a bent paperclip

[Pogo pin diagram](https://github.com/corycorvus/VIVE-Tracker-Wiki/wiki/Hardware-Info#pogo-pins)

### 6. Complete Room Setup
