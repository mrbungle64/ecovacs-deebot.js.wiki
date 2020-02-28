| event | possible type values |
| ------- | ------- |
| BatteryInfo | |
| CleanReport | [`auto`, `stop`, `border`, `spot`, `SpotArea`, `singleroom`, `going`] |
| ChargeState | [`going`, `slot_charging`, `idle`, ] |
| LifeSpan | [`Brush`, `brush`] |
| LifeSpan | [`SideBrush`, `side_brush`, `sideBrush`] |
| LifeSpan | [`DustCaseHeap`, `dust_case_heap`, `heap`] |

## Deebot Slim 2 (XMPP, XML)

| event | type | attribute | value(s)/range |
| ------- | --------- | --------- | --------- |
| BatteryInfo | | `power` | [`000`-`100`] |
| LifeSpan | `SideBrush` | `val` | `val`: [`0-100`], `total`: `100` |
| LifeSpan | `DustCaseHeap` | `val` | `val`: [`0-100`], `total`: `100` |

## Deebot Ozmo 930 (XMPP, XML)

| event | type | attribute | value(s)/range |
| ------- | --------- | --------- | --------- |
| BatteryInfo | | `power` | [`0`-`100`] |
| LifeSpan | `Brush` | `left` | `left`: [`0-18000`], `total`: `18000` |
| LifeSpan | `SideBrush` | `left` | `left`: [`0-9000`], `total`: `9000` |
| LifeSpan | `DustCaseHeap` | `left` | `left`: [`0-7200`], `total`: `7200` |
| WaterLevel | | `v` | [`1-4`] |
| WaterBoxInfo | | `on`  | [`0`,`1`] |
| DustCaseST | | `st` | [`0`,`1`] |