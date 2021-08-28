There are shortcut functions available to run actions on your bot.

Please note that some shortcuts are not working on some models.
This depends on the feature set of the device and also whether the function has been implemented (correctly) for the model.

### Cleaning

```javascript
vacbot.run("Clean"); // auto clean
vacbot.run("Edge");
vacbot.run("Spot");
vacbot.run("SpotArea", "start", areas);
vacbot.run("CustomArea", "start", boundaryCoordinates, numberOfCleanings);
// version >= 0.6.2
vacbot.clean();
vacbot.edge();
vacbot.spot();
vacbot.spotArea(areas);
vacbot.customArea(boundaryCoordinates, numberOfCleanings);
```

### Various control commands

```javascript
vacbot.run("Charge"); // return to charging station
vacbot.run("Stop");
vacbot.run("Pause");
vacbot.run("Resume"); // resume if paused
// version >= 0.6.2
vacbot.charge();
vacbot.stop();
vacbot.pause(mode); // default mode = 'auto'
vacbot.resume();
```

### Retrieve states

```javascript
vacbot.run("GetCleanState"); // retrieve the cleaning status
vacbot.run("GetChargeState"); // retrieve the charging status
vacbot.run("GetBatteryState"); // retrieve the battery level
vacbot.run("GetSleepStatus"); // retrieve info if the vacuum is in sleeping mode
```

### Cleaning log and consumable

```javascript
vacbot.run("GetCleanLogs");
vacbot.run("GetCleanSum");
vacbot.run("GetLifeSpan"); // retrieve combined LifeSpan event
vacbot.run("GetLifeSpan", "main_brush"); // deprecated
vacbot.run("GetLifeSpan", "side_brush"); // deprecated
vacbot.run("GetLifeSpan", "filter"); // deprecated
vacbot.run("ResetLifeSpan", "main_brush");
vacbot.run("ResetLifeSpan", "side_brush");
vacbot.run("ResetLifeSpan", "filter");
```

### Voice and sound

You can find a list of soundIDs [here](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/playSound#available-sound-ids).

```javascript
vacbot.run("PlaySound"); // soundID = 0 "startup music chime"
vacbot.run("PlaySound", soundID);
// Volume settings: 950 type devices only
vacbot.run("GetVolume");
vacbot.run("SetVolume", volume); // value range: 0-10
// version >= 0.6.2
vacbot.playSound(soundID)
```

### Position

```javascript
vacbot.run("GetPosition"); // retrieve current position of the vacuum
vacbot.run("GetChargerPos"); // retrieve charging position
vacbot.run("Relocate"); // send command to relocate position
```

### Map data, spot areas and virtual boundaries

```javascript
vacbot.run("GetMaps"); // retrieve map data
vacbot.run("GetSpotAreas", mapID); // retrieve spot areas
vacbot.run("GetVirtualBoundaries", mapID); // retrieve virtual boundaries
vacbot.run("GetMaps", true); // retrieve combined map data
```

#### Map image data

These commands currently work on [950 type models](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/950-type-models-(MQTT-JSON)) only and are classified as experimental for now.

```js
vacbot.run('GetMapImage', mapID, 'outline'); // Get image data for specified map
vacbot.run('GetMapImage', mapID, 'wifiHeatMap'); // Get image data for WiFi heat map
```

#### Spot areas

```javascript
vacbot.run("GetSpotAreaInfo", mapID, spotAreaID); // retrieve various data for a spot area
vacbot.run("RenameSpotArea", mapSetID, spotAreaID, name) // works only with a few models (e.g. OZMO 930)
```

#### Virtual boundaries

boundaryType:
* `vw` = virtual wall
* `mw` = no-mop-zone

```javascript
vacbot.run("GetVirtualBoundaryInfo", mapID, boundaryID, boundaryType); // retrieve various data for a virtual boundary
vacbot.run("DeleteVirtualBoundary", mapID, boundaryID, boundaryType); // delete a virtual boundary
// boundaryCoordinates are passed as a string with a comma-separated 
// list of boundaries (x, y pairs), formatted like an array.
// example: "[-1072,-3142,-1072,-4240,1349,-4240,1349,-3142]"
vacbot.run("AddVirtualBoundary", mapID, boundaryCoordinates, boundaryType);
```

### Vacuum power

```javascript
vacbot.run("GetCleanSpeed"); // retrieve vacuum power value
vacbot.run("SetCleanSpeed", level); // value range: 1-4
```

### Mopping and waterbox

```javascript
vacbot.run("GetWaterLevel"); // retrieve mopping water amount
vacbot.run("SetWaterLevel", level); // Water level adjustment - value range: 1-4
vacbot.run("GetWaterBoxInfo"); // indicates if waterbox is installed
```

### Various other commands

```javascript
vacbot.run("GetNetInfo");
vacbot.run("EnableDoNotDisturb", "22:00", "08:00"); // 950 type devices
vacbot.run("EnableDoNotDisturb"); // some other devices
vacbot.run("DisableDoNotDisturb");
vacbot.run("GetOnOff", "do_not_disturb");
vacbot.run("GetOnOff", "continuous_cleaning");
vacbot.run("GetOnOff", "silence_voice_report");
vacbot.run("SetOnOff", "do_not_disturb", value); // 0 = off, 1 = on
vacbot.run("SetOnOff", "continuous_cleaning", value); // 0 = off, 1 = on
vacbot.run("SetOnOff", "silence_voice_report", value); // 0 = off, 1 = on
vacbot.run("EnableAdvancedMode");
vacbot.run("DisableAdvancedMode");
vacbot.run("GetAdvancedMode");
vacbot.run("GetSchedule");
vacbot.run('GetError');
```

#### Auto empty station

```javascript
vacbot.run("GetAutoEmpty"); // retrieve info if auto empty is enabled
vacbot.run("SetAutoEmpty", value); // 0 = disabled, 1 = enabled
```

#### Manual control

Please note:
- Each command is executed only 1 time by the Ecovacs API.
- You must first execute another command before the command can be executed the next time.

```javascript
vacbot.run("MoveBackward");
vacbot.run("MoveLeft");
vacbot.run("MoveRight");
vacbot.run("MoveForward");
```