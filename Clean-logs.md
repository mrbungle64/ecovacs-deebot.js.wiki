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

|key|IOTDEVMANAGERAPI|LGLOGAPI|type|
|-|-|-|-|
|id||id|string|
|timestamp|s|ts|unix timestamp|
|length|l|last|integer|
|squareMeters|a|area|integer|
|imageURL||imageUrl|url|
|type||type|string|
|trigger|t||string|
|stopReason|f|stopReason|string|
|-||aiavoid|boolean (?)|
|-||aitypes|array|