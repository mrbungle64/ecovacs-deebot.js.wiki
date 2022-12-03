# Befehle

`SetUVCleaner(enable)`
* `enable` = aktivieren ja/nein (`1`/`0`)
* Beschreibung: aktiviert oder deaktiviert die UV-C-Lampe während des Reinigungsvorgangs (soll gegen Bakterien, Viren und Hausstaubmilben helfen)

`SetHumidifierLevel(level, enable)`
* `level` = zu erreichende Luftfeuchtigkeit in % (in der App: 45 = "Niedrigere Luftfeuchtigkeit", 55 = "Gemütlich", 65 = "Höhere Luftfeuchtigkeit")
* `enable` = aktivieren ja/nein (`1`/`0`)
* Beschreibung: Befeuchtet die Luft während des Reinigungsvorgangs
* Erforderliches Zubehör: https://www.ecovacs.com/de/deebot-winbot-accessories/fog-free-humidification-module

`SetFreshenerLevel(level, enable)`
* `level` = intensität `1-3` (`1` = "Licht", `2` = "Standard", `3` = "Kraftvoll")
* `enable` = aktivieren ja/nein (`1`/`0`)
* Beschreibung: Befeuchtet die Luft während des Reinigungsvorgangs
* Erforderliches Zubehör: https://www.ecovacs.com/de/deebot-winbot-accessories/air-freshener-module

`SetAtmoLight(intensity)`
* `intensity` = `0-4` (`0` = Aus, `4` = "Hell")
* Beschreibung: Beleuchtung des AirBot

`SetBlueSpeaker(enable)`
* `enable` = aktivieren ja/nein (`1`/`0`)
* Beschreibung: AirBot kann als BT-Lautsprecher verwendet werden
* `resetTime` (momentan fix eingestellt auf 1 Minute) ist dabei die Zeit, die der AirBot im "Kopplungsmodus" ist
* `name` (der Bluetooth-Gerätename)

`SetThreeModule(level, type, enable)`
* `level` = Level oder Intensität, je nach gewählten Type
* `type` = Modultype, für den die Einstellungen getroffen werden sollen (smell, humidify, uvLight)
* `enable` = aktivieren ja/nein (`1`/`0`)
* Beschreibung: Ändert die Moduleinstellungen für den UV-C-Reiniger, Lufterfrischer und Luftbefeuchter

`SinglePoint_V2(spotCoordinates)`
* `spotCoordinates` = Koordinaten des Reinigungspunktes
* Beschreibung: Startet die Luftreinigung an den angegebenen Koordinaten,
* relativ von der Ladeststation gesehen (`0,0` = Position der Ladestation)

`Area_V2()`
* Beschreibung: Startet die Luftreinigung an dem über "SetMapSet_V2" angegeben Bereich

`SetMapSet_V2(mapArray)`
* `mapArray`: Array mit Karteninformationen
* Beschreibung: Definiert, in welchem Raum die Reinigung gestartet werden soll

`GetMapSet_V2()`
* Beschreibung: wie `GetMapSet`

`Clean_V2(mode, action)`
* `mode` = (`move`, `spot`, `area`, `singlePoint`)
* `action` = (`start`, `pause`, `stop`, `resume`)
* Beschreibung:
* Speziell für den AirBot Z1 sind folgende Werte für `mode` möglich:
  * `move`: "Mobile Luftreinigung" -> Roboter fährt durch alle Räume durch und reinigt die Luft
  * `spot`: "Grund-" -> Roboter reinigt an der Stelle die Luft, an der er sich gerade befindet
  * `area`: "Bereich" -> Roboter fährt zum auf der Karte gewählten Bereich und beginnt mit der Luftreinigung
  * `singlePoint`: "Punkt" -> Startet die Luftreinigung an den angegebenen Koordinaten

`GetAirQuality()`
* Beschreibung: Ruft die aktuellen Luftqualtitäswerte ab