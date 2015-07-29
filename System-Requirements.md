```gherkin
Feature: Lobby

  Scenario: Wait for players
    Given the system is in the 'LOBBY' state
    When all players have joined the game
    Then the system moves into the 'SHUFFLE_CARDS' state
```

```gherkin
Feature: Setup

  Scenario: Shuffle cards
    When the system enters the 'SHUFFLE_CARDS' state
    Then the system shuffles the 72 cards
    And the system moves into the 'ALLOCATE_ARMIES' state

  Scenario: Allocate armies
    When the system enters the 'ALLOCATE_ARMIES' state
    Then the system allocates armies to each player
    And the system moves into the 'DISTRIBUTE_TERRITORIES' state

  Scenario: Distribute territories
    When the system enters the 'DISTRIBUTE_TERRITORIES' state
    Then the system randomly allocates all the territories to the players
    And the system places one army on each territory from the player that owns the territory
    And the system moves into the 'SELECT_STARTING_PLAYER' state

  Scenario: Select starting player
    When the system enters the 'SELECT_STARTING_PLAYER' state
    Then the system selects a random player to be the current player
    And the system moves into the 'PLACING_ARMIES' state
```

```gherkin
Feature: Trading

  Scenario: Trading
    Given the system is in the 'TRADING' state
    And the current player has cards to trade
    When the current player trades a card
    Then the system allocates the armies from the traded card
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

    And the system moves to the 'FORTIFYING' state

  Scenario: Winning a battle
    Given the system is in the 'ATTACKING' state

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