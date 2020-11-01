|property||
|-|-|
|name|Deebot Ozmo 930|
|type|XMPP|
|remote control|-|
|laser|x|
|camera|-|
|mopping|x|

## Events

See also [[Events]]

Some of the events with different attributes or value range are:
## [[Deebot Ozmo 930]]

| event | type | attribute | value(s)/range | self-triggering |
| ------- | --------- | --------- | --------- | --------- |
| [[BatteryInfo]] | | `power` | [`0`-`100`] | |
| [[ChargeState]] | [`going`, `SlotCharging`, `Idle` ] | | | x | |
| [[LifeSpan]] | `Brush` | `left` | `left`: [`0-18000`], `total`: `18000` | |
| [[LifeSpan]] | `SideBrush` | `left` | `left`: [`0-9000`], `total`: `9000` | |
| [[LifeSpan]] | `DustCaseHeap` | `left` | `left`: [`0-7200`], `total`: `7200` | |
| [[WaterLevel]] | | `v` | [`1-4`] | |
| [[WaterBoxInfo]] | | `on`  | [`0`,`1`] | x |
| [[DustCaseST]] | | `st` | [`0`,`1`] | x |