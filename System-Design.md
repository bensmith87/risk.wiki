A distributed system will be created with the components: Master, Players and Data Store.
The Master will manage the game play,
the Players will allow users to interact with the Master and
the Data Store will store the state of the game.

All communication between system components will be via messages.
Players will send game plays as messages directly to the Master,
the Master will store the game state in the Data Store and
the Data Store will notify the Players of changes to the game state.

```plantuml
[Master] as M
[Data Store] as DS
[Player] as P

M --> DS : writeState
DS --> P : updateState
P --> M : command
```
![System Design](http://www.plantuml.com/plantuml/img/DSqn2iCm44JHVawn5_05KWGNRWK2bSB546qHiEmWhJ6-lJScAUSnyCTkRBRN1SY1tRJDmYu1UQ9HacrDRvaISbnu_WuH238CJtTvoD7Ufibe2jzVZgxxf_3FyTRW-jfgvLg0KTVYuGi0)

# Start Lobby
When the system starts cold the Master will initiate into the Lobby.
```plantuml
Master -> "Data Store" : writeGameState(LOBBY)
```
![Start Lobby](http://www.plantuml.com/plantuml/img/yqqiBaajKj2rKr1oIIn9L0WkoIzALLAmKYWloYn9TK_CJGqkIIn9rV3nTtAAr0G0)

# Warm Start
If there is already a game in progress (Data in the Data Store) when the Master starts, then the Master will attempt to continue the game.
```plantuml
Master -> "Data Store" : requestGameState
"Data Store" -> Master : updateGameState
```

# Player Joins Lobby
```plantuml
Player -> Master : join
Master -> "Data Store" : writePlayer(LOBBY)
"Data Store" -> Player : gameStateUpdated(LOBBY)
Player -> Player : showLobby
```
![Join Lobby](http://www.plantuml.com/plantuml/img/2yX9h4mjKj2rK_1DB2u1igmKil8pyxYWFA2uaajYIQ92S4b-KQeIKBQyABCarJqnDpMu9B4aLSF7tyafKfCBHH5GKm34M2k5T9ZAq88K89a2qn00jnUkj3WZlzmdFocfaWi0)

# Rejoin Game

# Start Game
```plantuml
Player -> Master : ready
alt All Ready
  Master -> Master : setup
  loop each card
    Master -> "Data Store" : writeCard
  end
  loop each army
    Master -> "Data Store" : writeArmy
  end
  Master -> "Data Store" : writeGameState(GAME)
  "Data Store" -> Player : gameStateUpdated(GAME)
  Player -> Player : showGame
end
```
![Start Game](http://www.plantuml.com/plantuml/img/ZP3D2i8m383lUugmanvyWHs4ehBJe3XyWB069tIsj97HjpTQLhQBU0dv-RxIH5jC5E1mX0uZIzP083IfGikWh8Nhju9bl0OZySlBo3hdWN0OOS1WfB6cwpCoGiykK2tE71vCfupHqsni35FwmrOPo_PljCM9UaQcNQkworxu3IMMplitS5_GcpSIJJ5qkL1Xu-ZcpzEL_E4D)


# Notes
## Master
On start, the Master will initialise to the state of the data in the Data Store.
This will ease the writing of system level tests and will increase the robustness of the system.

## Player

## Data Store
The following records will be stored in the Data Store:
 * Card
    * Face
    * Owner
 * Player
 * Army
    * Rank
    * Territory
 * Game State
   * State Enum
   * Current Player