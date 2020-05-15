## SteamVR tracking without HMD

### 1. enable default null driver

C:\Program Files (x86)\Steam\steamapps\common\SteamVR\drivers\null\resources\settings

default.vrsettings

        "enable": true,


### 2. change steamvr vr settings

C:\Program Files (x86)\Steam\config

steamvr.vrsettings
      "requireHmd" : false,
      "forcedDriver" : "null",
      "activateMultipleDrivers" : true,
      "enableHomeApp" : false,


## SteamVR Room Setup without an HMD

### 1. Start SteamVR

### 2. pair tracker

### 3. assign role - "Held in Hand"

### 4. start room setup

### 5. connect pogo pins 2+4 (ground + trigger) to activate trigger
Note: use a small piece of wire or a bent paperclip

### 6. Complete Room Setup
