| event | possible type values | remark |
| ------- | ------- | ------- |
| [[BatteryInfo]] | | |
| [[CleanReport]] | [`auto`, `stop`, `border`, `spot`, `SpotArea`, `singleroom`, `going`] | |
| [[ChargeState]] | [`Going`, `SlotCharging`, `Idle` ] | |
| [[LifeSpan]] | [`Brush`, `brush`] | |
| [[LifeSpan]] | [`SideBrush`, `side_brush`, `sideBrush`] | |
| [[LifeSpan]] | [`DustCaseHeap`, `dust_case_heap`, `heap`] | |

## Deebot Slim 2 (XMPP, XML)

| event | type | attribute | value(s)/range | self-triggering | remark |
| ------- | --------- | --------- | --------- | --------- | --------- |
| [[BatteryInfo]] | | `power` | [`000`-`100`] | | |
| [[ChargeState]] | [`going`, `SlotCharging`, `Idle` ] | | | x | | |
| [[LifeSpan]] | [`SideBrush`, `DustCaseHeap`] | `val` | `val`: [`0-100`], `total`: `100` | | |

## Deebot Ozmo 930 (XMPP, XML)

| event | type | attribute | value(s)/range | self-triggering | remark |
| ------- | --------- | --------- | --------- | --------- | --------- |
| [[BatteryInfo]] | | `power` | [`0`-`100`] | | `td` attr. missing |
| [[ChargeState]] | [`going`, `SlotCharging`, `Idle` ] | | | x | | |
| [[LifeSpan]] | `Brush` | `left` | `left`: [`0-18000`], `total`: `18000` | | |
| [[LifeSpan]] | `SideBrush` | `left` | `left`: [`0-9000`], `total`: `9000` | | |
| [[LifeSpan]] | `DustCaseHeap` | `left` | `left`: [`0-7200`], `total`: `7200` | | |
| [[WaterLevel]] | | `v` | [`1-4`] | | `td` attr. missing |
| [[WaterBoxInfo]] | | `on`  | [`0`,`1`] | x | |
| [[DustCaseST]] | | `st` | [`0`,`1`] | x | |