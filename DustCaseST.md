Status if the dustbox is installed.

Currently it's only working for [[Deebot Ozmo 930]] and [[Deebot Ozmo 710/711]].

For [[Deebot Slim 2]] and [[Deebot 900/901]] it's not possible to get that information.

For [[Deebot Ozmo 950]] you can use the error message instead (`110`: `NoDustBox: Dust Bin Not installed`)

|DustCaseST|[[Deebot Ozmo 930]]|[[Deebot Ozmo 710/711]]|
|-|-|-|
|type|-|-|
|attribute|`st`|`st`|
|value(s)|`0`,`1`|`""`,`1`|
|self-triggering|yes||

Unfortunately, the implementation of Ecovacs varies from model to model.

Modell | installed | not installed
--- | --- | ---
[[Deebot Ozmo 930]] | `1` | `0`
[[Deebot Ozmo 710/711]] | `""` | `1`