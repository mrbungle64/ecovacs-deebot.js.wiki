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

|key|IOTDEVMANAGERAPI|LGLOGAPI|
|-|-|-|
|id||id|
|timestamp|s|ts|
|length|l|last|
|squareMeters|a|area|
|imageURL||imageUrl|
|type||type|
|trigger|t||
|stopReason|f|stopReason|