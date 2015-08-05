```plantuml
[*] --> LOBBY

LOBBY --> TRADING : / setup

TRADING -down-> PLACING_ARMIES
PLACING_ARMIES -right-> ATTACKING
ATTACKING -up-> FORTIFYING
FORTIFYING -left-> TRADING : / next player

ATTACKING --> [*]
```
![States](http://www.plantuml.com/plantuml/img/SoWkIImgAStDuUAArefLqDMrK_3nTtAAv0AJO7v8aAEBfv-xWfM2la9nQabf0HSNJ4Wt9Ryy3wWamCVH6SYFTmpozNGDvaBbAkWMPQPdb02LEOQ4E3fx0sMuu2m5tT82e8oRVr28friaI0h1LD3DIKqhGND1Ncf5YK91Jc9bQX4NiZ50PK0FS74vfEQb0Bq30000)

System requirements are stored in gherkin feature files in [src/cucumber/resources](https://github.com/bensmith87/risk/tree/master/src/cucumber/resources).