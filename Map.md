# Map


## Events
Following events are emitted by the library and contain JSON as message (examples, see below):

| Event              | Description                                        | Ozmo 950 command (on/report events are also considered) |
|--------------------|----------------------------------------------------|---------------------------------------------------------|
| Maps               | available maps (max. 2 for Ozmo 950)               | getCachedMapInfo                                        |
| MapSpotAreas       | available spotAreas per map (as array)             | getMapSet type='ar'                                     |
| MapSpotAreaInfo    | details of one spotArea                            | getMapSubSet type='ar'                                  |
| MapVirtualWalls    | available virtual walls and no go zones (as array) | getMapSet type='vw'                                     |
| MapVirtualWallInfo | details of one virtual wall or no go zone          | getMapSubSet type='vw'                                  |
| MapNoMopZones      | available no mopping zones (as array)              | getMapSet type='mw'                                     |
| MapNoMopZoneInfo   | details of one no mopping zone                     | getMapSubSet type='mw'                                  |


## Example event messages:
```
MapInfo
{
	[{
		"mapID": "1260001067",
		"mapIndex": 0,
		"mapStatus": 1,
		"mapIsCurrentMap": false,
		"mapIsBuilt": true,
		"mapName": "EG"
	},
	{
		"mapID": "1307200506",
		"mapIndex": 1,
		"mapStatus": 1,
		"mapIsCurrentMap": true,
		"mapIsBuilt": false,
		"mapName": "OG"
	}]
}

MapSpotAreas
{
	"mapID": "1307200506",
	"mapSetID": "207",
	"mapSpotAreas": [{
		"mapSpotAreaID": "2"
	},
	{
		"mapSpotAreaID": "0"
	},
	{
		"mapSpotAreaID": "1"
	}]
}

MapSpotAreaInfo
{
	"mapSpotAreaID": "0",
	"mapSpotAreaName": "A",
	"mapID": "1307200506"
}


MapVirtualWalls
{
	"mapID": "1307200506",
	"mapVirtualWalls": [{
		"mapVirtualWallID": "7"
	},
	{
		"mapVirtualWallID": "11"
	},
	{
		"mapVirtualWallID": "14"
	},
	{
		"mapVirtualWallID": "16"
	}]
}
MapVirtualWallInfo
{
	"mapVirtualWallID": "16",
	"mapVirtualWallDimensions": "[-3386,-4560,-107,-4530]",
	"mapID": "1307200506"
}

MapNoMopZones
{
	"mapID": "1307200506",
	"mapNoMopZones": [{
		"mapNoMopZoneID": "12"
	}]
}
MapNoMopZoneInfo
{
	"mapVirtualWallID": "12",
	"mapVirtualWallDimensions": "[-1071,-2228,-1071,-4073,-2298,-4073,-2298,-2228]",
	"mapID": "1307200506"
}

```