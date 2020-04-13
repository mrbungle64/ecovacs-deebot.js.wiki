### Supported models
* [[Deebot Slim 2]] (XMPP)
* [[Deebot 900/901]] (MQTT/XML)
* [[Deebot Ozmo 930]] (XMPP)
* [[Deebot Ozmo 950]] (MQTT/JSON)

### Theses models are known to work
* [[Deebot 601]] (MQTT/XML)
* [[Deebot 610]] (XMPP)
* [[Deebot 710/711]] (MQTT/XML)
* [[Deebot 900/901]] (MQTT/XML)
* [[Deebot Ozmo 610]] (MQTT/XML)
* [[Deebot Ozmo 900]] (MQTT/XML)

### These models should work
* [[Deebot N79T]]
* [[Deebot M88]] (XMPP)
* [[Deebot 501]]
* [[Deebot 600/605]] (MQTT/XML)
* [[Deebot Ozmo 920]] (MQTT/JSON)

## What is working in detail

### [[consumable]]

| model | filter | main_brush | side_brush |
| - | - | - | - |
| [[Deebot Slim 2]] | x | n/a | x |
| [[Deebot 710/711]] | x | x | x |
| [[Deebot 900/901]] | x | x | x |
| [[Deebot Ozmo 601]] | x | x | x |
| [[Deebot Ozmo 610]] | x | x | x |
| [[Deebot Ozmo 900]] | x | x | x |
| [[Deebot Ozmo 930]] | x | x | x |
| [[Deebot Ozmo 950]] | x | x | x |

### buttons and control

#### models with spot and edge functions

| model | [[pause]] | [[spot]] | [[edge]] | [[PlaySound]] |
| - | - | - | - | - |
| [[Deebot Slim 2]] | n/a | x | x | n/a | x | n/a | n/a |
| [[Deebot 600/601/605]] | | x | x | |
| [[Deebot 710/711]] | | x | x | x |
| [[Deebot Ozmo 610]] | x | x | x | x | x | X | x |

#### models with spot and custom area functions

| model | [[pause]] | [[spotArea]] | [[customArea]] | [[PlaySound]] | [[WaterLevel]] |
| - | - | - | - | - | - |
| [[Deebot 900/901]] | x | x | x | | n/a |
| [[Deebot Ozmo 900]] | x | x | x | x | x |
| [[Deebot Ozmo 930]] | x | x | x | x | x |
| [[Deebot Ozmo 950]] | x | x | x | x | x |

### info and status

| model | [[ChargeState]] | [[CleanReport]] | [[WaterLevel]] | [[WaterBoxInfo]] | [[DustCaseST]] | [[Error]] |
| - | - | - | - | - | - | - |
| [[Deebot Slim 2]] | x | x | n/a | n/a | | x |
| [[Deebot 600/601/605]] | x | x | | | | |
| [[Deebot 710/711]] | x | x | n/a | n/a | | |
| [[Deebot 900/901]] | x | x | n/a | n/a | | |
| [[Deebot Ozmo 610]] | x | x | x | | | |
| [[Deebot Ozmo 900]] | | | | | | |
| [[Deebot Ozmo 930]] | x | x | x | x | x | x |
| [[Deebot Ozmo 950]] | x | x | x | x | | x |

For all models listed above the following infos are working:
* [[BatteryInfo]]