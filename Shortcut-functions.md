There are shortcut functions available to run actions on your bot.
```javascript
vacbot.run("Clean", mode, action);
vacbot.run("SpotArea", action, area);
vacbot.run("CustomArea", action, map_position, cleanings);
vacbot.run("Edge");
vacbot.run("Spot");
vacbot.run("Stop");
vacbot.run("Pause");
vacbot.run("Charge");
vacbot.run("GetCleanState");
vacbot.run("GetChargeState");
vacbot.run("GetBatteryState");
vacbot.run("PlaySound");
vacbot.run('GetLifeSpan', 'main_brush');
vacbot.run('GetLifeSpan', 'side_brush');
vacbot.run('GetLifeSpan', 'filter');
vacbot.run('GetWaterLevel');
vacbot.run('SetWaterLevel', level);
```

## Functions

| shortcut | arguments | remark * |
| ------- | ------- | ------- |
| [[Charge]] | `mode`=`auto`, `action`=`start` | |
| [[Clean]] | | |
| [[CustomArea]] | `action`=`start`, `area` (`x1,y1,x2,y2`), `cleanings` [`1`,`2`] | |
| [[Edge]] | | |
| [[Pause]] | | |
| [[PlaySound]] | | `sid`=`0` |
| [[Spot]] | | |
| [[SpotArea]] | `action`=`start`, `area` (comma separated list) | |
| [[Stop]] | | |
| [[SetWaterLevel]] | [`1-4`] | |
| [[GetLifeSpan]] | `component` [`main_brush`,`side_brush`,`filter`] |

*) argument `id` = (ramdom number) required for Deebot Ozmo 930