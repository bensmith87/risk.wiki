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

```gherkin
Feature: Lobby

  Scenario: Not enough players
    Given the system is waiting for players
    And less than 3 players have joined the game
    When all players are ready to play
    Then the system is waiting for players

  Scenario: Start the game with more than 2 players
    Given the system is waiting for players
    And <players> players have joined the game
    When all players are ready to play
    And the system moves into the 'TRADING' state

    Examples:
      | players |
      |  3      |
      |  6      |

  Scenario: Deny access to the lobby once it's full
    Given the system is waiting for players
    And 6 players have joined the game
    When another player tries to join the game
    Then the system does not let them join
```

```gherkin
Feature: Setup

  Scenario: Shuffle cards
    When all players are ready to play
    Then the system shuffles the 44 cards
    And the deck contains one of each of the following cards:
      | territory              | rank      |
      |  Afghanistan           |  Infantry  |
      |  Alaska                |  Infantry  |
      |  Alberta               |  Infantry  |
      |  Argentina             |  Infantry  |
      |  Brazil                |  Artillery | 
      |  Central America       |  Calvary   |
      |  China                 |  Calvary   | 
      |  Congo                 |  Calvary   | 
      |  East Africa           |  Artillery | 
      |  Eastern Australia     |  Infantry  | 
      |  Eastern United States |  Artillery | 
      |  Egypt                 |  Infantry  | 
      |  Great Britain         |  Calvary   | 
      |  Greenland             |  Calvary   | 
      |  Iceland               |  Infantry  | 
      |  India                 |  Infantry  | 
      |  Indonesia             |  Calvary   | 
      |  Irkutsk               |  Infantry  | 
      |  Japan                 |  Infantry  | 
      |  Kamchatka             |  Calvary   | 
      |  Madagascar            |  Infantry  | 
      |  Middle East           |  Artillery | 
      |  Mongolia              |  Artillery | 
      |  New Guinea            |  Calvary   | 
      |  North Africa          |  Infantry  | 
      |  Northern Europe       |  Calvary   | 
      |  Northwest Territories |  Artillery | 
      |  Ontario               |  Calvary   | 
      |  Peru                  |  Calvary   | 
      |  Quebec                |  Artillery | 
      |  Scandinavia           |  Artillery | 
      |  Siam                  |  Artillery | 
      |  Siberia               |  Artillery | 
      |  South Africa          |  Artillery | 
      |  Southern Europe       |  Calvary   | 
      |  Ukraine               |  Artillery | 
      |  Ural                  |  Calvary   | 
      |  Venezuela             |  Artillery | 
      |  Western Australia     |  Artillery | 
      |  Western Europe        |  Infantry  | 
      |  Western United States |  Infantry  | 
      |  Yakutsk               |  Calvary   | 
    And the deck contains two wild cards

  Scenario: Allocate infantry
    Given there are <players> players
    When the game starts
    Then the system allocates <infantry> infantry to each player

    Examples:
      | players | infantry |
      |  3      |  35      |
      |  4      |  30      |
      |  5      |  25      |
      |  6      |  20      |

  Scenario: Distribute territories
    When all players are ready to play
    Then the system randomly allocates all the territories to the players
    And the system places one infantry on each territory from the player that owns the territory

  Scenario: Select starting player
    When all players are ready to play
    Then the system selects a random player to be the current player
```

```gherkin
Feature: Getting armies

  Scenario: Drafting
    Given the current player owns all the territories in <continents_owned> and <extra_territories>
      | continent      | territories                                                                                                                       |
      |  North America |  Alaska, Alberta, Central America, Eastern United States, Greenland, Northwest, Territory, Ontario, Quebec, Western United States |
      |  South America |  Argentina, Brazil, Peru, Venezuela                                                                                               |
      |  Europe        |  Great Britain, Iceland, Northern Europe, Scandinavia, Southern Europe, Ukraine, Western Europe                                   |
      |  Africa        |  Congo, East Africa, Egypt, Madagascar, North Africa, South Africa                                                                |
      |  Asia          |  Afghanistan, China, India, Irkutsk, Japan, Kamchatka, Middle East, Mongolia, Siam, Siberia, Ural, Yakutsk                        |
      |  Australia     |  Eastern Australia, Indonesia, New Guinea, Western Australia                                                                      |
    When the system enters the 'TRADING' state
    Then the current player gets min(floor(number_of_territories_owned / 3), 3) + continent_bonus = <armies> armies
        | continent      | continent_bonus |
        |  North America |  5              |
        |  South America |  2              |
        |  Europe        |  5              |
        |  Africa        |  3              |
        |  Asia	         |  7              |
        |  Australia	 |  2              |

      Examples:
        | continents_owned | extra_territories     | armies |
        |  Africa          |                       |  6     |
        |  Asia and Europe |  Alaska and Greenland |  19    |

  Scenario: Trading
    Given the system is in the 'TRADING' state
    And the current player has at least 3 cards of the same rank
    When the current player trades a set of 3 cards
    Then the system allocates the armies from the traded cards
    And the system moves to the 'PLACING_ARMIES' state
```

```gherkin
Feature: Placing armies

  Scenario: Placing armies
    Given the system is in the 'PLACING_ARMIES' state

    And the system moves to the 'ATTACKING' state
```

```gherkin
Feature: Attacking

  Scenario: Loosing a battle
    Given the system is in the 'ATTACKING' state
    Then the system moves to the 'FORTIFYING' state

  Scenario: Winning a battle
    Given the system is in the 'ATTACKING' state
    Then the system gives the current player a card
    And the system moves to the 'FORTIFYING' state

  Scenario: Winning the game
    Given the system is in the 'ATTACKING' state
    When all enemies are dead
    Then the system moves to the 'GAME_OVER' state
```

```gherkin
Feature: Fortifying

  Scenario: Fortifying
    Given the system is in the 'FORTIFYING' state

    Then the system sets the current player to the next player
    And the system moves to the 'TRADING' state
```

```gherkin
Feature: Game over

  Scenario: Game over
    Given the system is in the 'GAME_OVER' state
```