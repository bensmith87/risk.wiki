```gherkin
Feature: Risk

  Scenario: Start game
    Given the system is in the 'WAITING_FOR_PLAYERS' state
    When all players have joined the game
    Then the system moves into the 'GAME_SETUP' state
```