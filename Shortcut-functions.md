There are shortcut functions available to run actions on your bot.

### Cleaning

```javascript
vacbot.run("Clean"); // auto clean
vacbot.run("Edge");
vacbot.run("Spot");
vacbot.run("SpotArea", "start", areas);
vacbot.run("CustomArea", "start", boundaryCoordinates, numberOfCleanings);
```

### Various control commands

```javascript
vacbot.run("Charge"); // return to charging station
vacbot.run("Stop");
vacbot.run("Pause");
vacbot.run("Resume"); // resume if paused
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
vacbot.run("GetLifeSpan", "main_brush");
vacbot.run("GetLifeSpan", "side_brush");
vacbot.run("GetLifeSpan", "filter");
vacbot.run("ResetLifeSpan", "main_brush");
vacbot.run("ResetLifeSpan", "side_brush");
vacbot.run("ResetLifeSpan", "filter");
```

### Voice and sound

You can find a list of soundIDs [here](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/playSound#available-sound-ids).

```javascript
vacbot.run("PlaySound"); // soundID = 0 "startup music chime"
vacbot.run("PlaySound", soundID);
vacbot.run("GetVolume");
vacbot.run("SetVolume", volume); // value range: 0-10
```

### Position

```javascript
vacbot.run("GetPosition"); // retrieve current position of the vacuum
vacbot.run("GetChargerPos"); // retrieve charging position
vacbot.run("Relocate"); // send command to relocate position
```

### Map data and boundaries

```javascript
vacbot.run("GetMaps"); // retrieve map data
vacbot.run("GetSpotAreas", mapID); // retrieve spot areas
vacbot.run("GetSpotAreaInfo", mapID, spotAreaID); // retrieve various data for a spot area
vacbot.run("GetVirtualBoundaries", mapID); // retrieve virtual boundaries
// boundaryType:
//  "vw" = virtual wall
//  "mw" = no-mop-zone
vacbot.run("GetVirtualBoundaryInfo", mapID, virtualBoundaryID, boundaryType); // retrieve various data for a virtual boundary
vacbot.run("DeleteVirtualBoundary", mapID, virtualBoundaryID, boundaryType);
// boundaryCoordinates are passed as a string with a comma-separated list of boundaries (x, y pairs), formatted like an array.
// example: "[-1072,-3142,-1072,-4240,1349,-4240,1349,-3142]"
vacbot.run("AddVirtualBoundary", mapID, boundaryCoordinates, boundaryType);
// "RenameSpotArea" works only with a few models (e.g. OZMO 930)
vacbot.run("RenameSpotArea", mapSetID, mapSpotAreaID, name)
```

### Vacuum power

```javascript
vacbot.run("GetCleanSpeed"); // retrieve vacuum power value
vacbot.run("SetCleanSpeed", level); // value range: 1-4
```

### Mopping and waterbox

```javascript
vacbot.run("GetWaterLevel"); // retrieve mopping water amount
vacbot.run("SetWaterLevel", level); // value range: 1-4
vacbot.run("GetWaterBoxInfo"); // retrieve info if waterbox is installed
```

### Various other commands

```javascript
vacbot.run("GetNetInfo");
vacbot.run("GetOnOff", "do_not_disturb");
vacbot.run("GetOnOff", "continuous_cleaning");
vacbot.run("GetOnOff", "silence_voice_report");
vacbot.run("SetOnOff", "do_not_disturb", value); // 0 = off, 1 = on
vacbot.run("SetOnOff", "continuous_cleaning", value); // 0 = off, 1 = on
vacbot.run("SetOnOff", "silence_voice_report", value); // 0 = off, 1 = on
```

#### Auto empty station

```javascript
vacbot.run("GetAutoEmpty"); // retrieve info if auto empty is enabled
vacbot.run("SetAutoEmpty", value); // 0 = disabled, 1 = enabled
```