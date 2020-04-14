## Endpoints

You can receive clean logs by calling two different [endpoints](https://github.com/bmartin5692/sucks/blob/master/protocol.md#https) of Ecovacs API servers:
|short|constant|endpoint|device type|response type|
|-|-|-|-|-|
|IOT_API|IOTDEVMANAGERAPI|iot/devmanager.do|XMPP, MQTT|XML|
|LOG_API|LGLOGAPI|lg/log.do|MQTT|JSON|

## Commands

|name|endpoints|attributes|maps|
|-|-|-|-|
|`GetCleanLogs`|IOT_API|`count`||
|`GetCleanLogs`|LOG_API||x|

## Attributes

|key|IOT_API|LOG_API|type|format|
|-|-|-|-|-|
|id||id|string|`did@somenumber@resource`|
|timestamp|s|ts|integer|unix timestamp|
|lastTime|l|last|integer|number of seconds|
|squareMeters|a|area|integer|number of square meters|
|imageUrl||imageUrl|string|URL|
|type||type|string|[clean mode](https://github.com/mrbungle64/ecovacs-deebot.js/wiki/Clean-modes#mode)|
|trigger|t||string|see below|
|stopReason|f|stopReason|integer|see below|
|-||aiavoid|boolean (?)||
|-||aitypes|array||

### stopReason
#### LOG_API (Ozmo 950 only)
|stopReason|traffic light color in app|text in app|
|-|-|-|
|1|green|Cleaning complete|
|2|green|Cleaning has been ended manually|
|3|orange|Cleaning has been ended|

#### IOT_API
|value|stop reason|
|-|-|
|s|CLEAN_SUCCESSFUL|
|r|BATTERY_LOW|
|a|STOPPED_BY_APP|
|i|STOPPED_BY_IR|
|b|STOPPED_BY_BUTTON|
|w|STOPPED_BY_WARNING|
|f|STOPPED_BY_NO_DISTURB|
|m|STOPPED_BY_CLEARMAP|
|n|STOPPED_BY_NO_PATH|
|u|STOPPED_BY_NOT_IN_MAP|
|v|STOPPED_BY_VIRTUAL_WALL|

### Trigger
#### IOT_API
|value|trigger|
|-|-|
|a|APP|
|i|IR|
|b|BUTTON|
|s|SCHEDULE|
|p|SCHEDULE_FROM_APP|
|q|SCHEDULE_FROM_DEVICE|
|bp|PAUSE_FROM_BREAK|
|dnd|PAUSE_FROM_DISTURB|
|e|ERROR|