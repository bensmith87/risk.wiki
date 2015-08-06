# Master
```plantuml
interface IGameStateController
interface IGameState

IGameStateController <|.. Master
Master o-- IGameState : currentState

IGameState <|.. LobbyState
IGameState <|.. TradingState
IGameState <|.. PlacingState
IGameState <|.. AttackingState
IGameState <|.. FortifyingState
```

![Master](http://www.plantuml.com/plantuml/img/TT112i90343HVKwH2xG741SLGH4K1Br0EarbS9f0cYuA7jx2W8XELrcy_2pIZ4xcqv00eZXRJu7nTAI1RqxEUnKtJOcjo02bLTo-wXelD2u1v85QLLyTRZ1CPYp-ToR7PstRETiltOswA8yoNXE5LTovKtYkya7DOpz_71gMRldC6m00)

```plantuml
IGameState <|.. LobbyState
LobbyState +-- JoinLobbyProcessor
LobbyState +-- ReadyProcessor
LobbyState o-- IGameStateController
```

![Lobby](http://www.plantuml.com/plantuml/img/SoWkIImgAStDuUBoT4_CJGqkIIn9LR2fqTDJyCbFIge4yxcu46m5RLrT1Q_yp3omK41HVd9gSN5-4RgAeDJ452HPPEbye3J2BkVyl9AY_9oSLA0YXzIy5A1J0000)

```plantuml
IGameState <|.. TradingState
```

![Trading](http://www.plantuml.com/plantuml/img/SoWkIImgAStDuUBoT4_CJGqkIIn9LR2fqTDJ22bAJCdCImUBS74vfEQb09K10000)

```plantuml
IGameState <|.. PlacingState
```

![Placing](http://www.plantuml.com/plantuml/img/SoWkIImgAStDuUBoT4_CJGqkIIn9LR2fqTDJ2CX9JCxCImUBS74vfEQb09K10000)

```plantuml
IGameState <|.. AttackingState
```

![Attacking](http://www.plantuml.com/plantuml/img/SoWkIImgAStDuUBoT4_CJGqkIIn9LR2fqTDJS2mfIKpEpinB1ujnSJcavgK05G80)

```plantuml
IGameState <|.. FortifyingState
```

![Fortifying](http://www.plantuml.com/plantuml/img/SoWkIImgAStDuUBoT4_CJGqkIIn9LR2fqTDJSCilAibCgypCImSBSd4vfEQb05K20000)

# Player
```plantuml
MainWindow <|-- PlayerWindow
PlayerWindow +-- GameUpdatedProcessor
PlayerWindow o-- LobbyPane
PlayerWindow o-- GamePane
```

![Player Window](http://www.plantuml.com/plantuml/img/SoWkIImgAStDuUBoJSpC2y_CIyalLx2fqTLL2CX9h4mjWeXm8NCKj86oxecvgQ45AOabgIa1HVd9gSN5-KMeglA1gdpoav8g0nBpKZ6bG0Q0PRWSKlDIW2u00000)

# Data Store
```plantuml
DataStore +-- WriteRecordMessageProcessor
DataStore +-- DeleteRecordMessageProcessor
DataStore +-- RequestAllRecordsMessageProcessor
DataStore +-- DeleteAllRecordsMessageProcessor
```

![Data Store](http://www.plantuml.com/plantuml/img/SoWkIImgAStDuU9oIIn932x9BqfLqDRLLGWloYn93KfDpYzAyKqjBavCJmqeoay6ilABq5IwfEQa4gaqABMmDBMun34d1wAyc2YZyIZdSaZDIm6w7W00)