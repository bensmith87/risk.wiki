A distributed system will be created with the components: Master, Players and Data Store.
The Master will manage the game play,
the Players will allow users to interact with the Master and
the Data Store will store the state of the game.

All communication between system components will be via messages.
Players will send game plays as messages directly to the Master,
the Master will store the game state in the Data Store and
the Data Store will notify the Players of changes to the game state.

![System Design](https://raw.githubusercontent.com/wiki/bensmith87/risk/risk_system_design.png)

# Join Lobby
![Join Lobby](http://www.plantuml.com/plantuml/img/2yX9h4mjKj2rK_1DB2u1igmKil8pyxYWFA1u04I5bK9YSd9gGGbN05m7NAOu8x_S9pyfgH80)

# Start Game
```plantuml
Player -> Master : ready
alt All Ready
  Master -> Master : setup
  Master -> "Data Store" : writePlayers
  Master -> "Data Store" : writeCards
  Master -> "Data Store" : writeArmies
  Master -> "Data Store" : writeGameState
  "Data Store" -> Player : gameStateUpdated
  Player -> Player : showGame
end
```
![Start Game](http://www.plantuml.com/plantuml/img/XT112eD030NGlQS8xdk1BWhIGbU5eT83V4YmmbWbaoBUtbHHwcesGuR_I492n2HAfmizaCohCwc0fmBHg8gHdikFjlWV9h7lS8ZA6mnKMwzIEXYrDGdBX9HrLoZdLQLTAtbsHoUrmSJb8NU_BkIosT1hO7_PRTZFiQlqxiTVkq8-F0C0)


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