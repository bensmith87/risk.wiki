```gherkin
Feature: Lobby

  Scenario: Wait for players
    Given the system is in the 'LOBBY' state
    When all players have joined the game
    Then the system moves into the 'DISTRIBUTE_TERRITORIES' state
```

```gherkin
Feature: Setup

  Scenario: Distribute territories
    When the system enters the 'DISTRIBUTE_TERRITORIES' state
    Then the system randomly allocates all the territories to the players
    And the system moves into the 'ALLOCATE_ARMIES' state

  Scenario: Allocate armies
    When the system enters the 'ALLOCATE_ARMIES' state
    Then the system allocates armies to each player
    And the system moves into the 'INITIAL_PLACE_ARMIES' state

  Scenario: Initial army placement
    When the system enters the 'INITIAL_PLACE_ARMIES' state
    Then the system places one army on each territory from the player that owns the territory
    And the system moves into the 'SELECT_STARTING_PLAYER' state

  Scenario: Select starting player
    When the system enters the 'SELECT_STARTING_PLAYER' state
    Then the system selects a random player to be the current player
    And the system moves into the 'PLACING_ARMIES' state
```

```gherkin
Feature: Game play

  Scenario: Trading
    Given the system is in the 'TRADING' state
    And the current player has cards to trade
    When the current player trades a card
    Then the system allocates the armies from the traded card

  Scenario: Placing armies

  Scenario: Attacking

  Scenario: Fortifying

  Scenario: Winning
```