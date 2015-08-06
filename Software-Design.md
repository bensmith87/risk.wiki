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
```

![Lobby](http://www.plantuml.com/plantuml/img/SoWkIImgAStDuUBoT4_CJGqkIIn9LR2fqTDJyCbFIge4yxcu46m5RLrT1Q_yp3omK41HVd9gSN5-4RgAeDJ452HPBeVKl1IWBG00)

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

# Data Store