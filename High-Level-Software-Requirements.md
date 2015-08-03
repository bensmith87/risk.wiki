# Master
```gherkin
Feature: Master

  Scenario: Start Lobby
    When the Master starts
    Then a WRITE_GAME_STATE message is sent to DATA_STORE with STATE = LOBBY
```

# Player

# Data Store