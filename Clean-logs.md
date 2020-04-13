## Endpoints

You can receive clean logs by calling two different [endpoints](https://github.com/bmartin5692/sucks/blob/master/protocol.md#https) of Ecovacs API servers:
|constant|endpoint|device type|response type|Maps|
|-|-|-|-|-|
|IOTDEVMANAGERAPI|iot/devmanager.do|XMPP, MQTT|XML||
|LGLOGAPI|lg/log.do|MQTT|JSON|x|

## Commands

|name|endpoints|attributes|
|-|-|-|
|`GetCleanLogs`|IOTDEVMANAGERAPI|`count`|
|`GetCleanLogs`|LGLOGAPI||

## Attributes

|key|IOTDEVMANAGERAPI|LGLOGAPI|type|format|
|-|-|-|-|-|
|id||id|string|`did@somenumber@resource`|
|timestamp|s|ts|unix timestamp||
|lastTime|l|last|integer|number of seconds|
|squareMeters|a|area|integer|number of square meters|
|imageUrl||imageUrl|url||
|type||type|string|[[Clean-modes]]|
|-|t||string||
|stopReason|f|stopReason|string||
|-||aiavoid|boolean (?)||
|-||aitypes|array||