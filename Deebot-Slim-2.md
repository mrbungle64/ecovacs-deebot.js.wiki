## Known issues

* It's not possible to get information about the dustbox

|property||
|-|-|
|name|Deebot Slim 2|
|type|XMPP/XML|
|remote control|x|
|laser|-|
|camera|-|
|mopping|(*)|

(*) yes, but non-controllable

## Events

See also [[Events]]

Some of the events with different attributes or value range are:

| event | type | attribute | value(s)/range | self-triggering |
| ------- | --------- | --------- | --------- | --------- |
| [[BatteryInfo]] | | `power` | [`000`-`100`] | |
| [[ChargeState]] | [`going`, `SlotCharging`, `Idle` ] | | | x | |
| [[LifeSpan]] | [`SideBrush`, `DustCaseHeap`] | `val` | `val`: [`0-100`], `total`: `100` | |