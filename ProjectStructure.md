## Project Structure

### Chute
A console application (*Chute.exe*) that executes the various demos in the solution.  Uncomment each demo individually in the Main method and then run the project to execute the demo.  The demos are store in extension methods that extend the *GameBoard* object and are ordered by where they fit in the [Developer's Survey of AI Methods]() presentation.

### ChutesAndLadders.Common
A common library used by all projects in the solution. This project holds the Entities, Interfaces, and common extension methods for the solution. The key items in this library include:

* **Player** - Represents a player of the game and holds the player's name, # of wins in the current simulation, and a reference to the strategy that the player is employing.

* **IGameStrategy** - An abstraction identifying the structure of an object that can make decisions on behalf of a player with regard to game strategy. Each implementation of this interface is an AI that makes decisions about how to play the game based on the current situation.  The primary method is the **GetMove** method which takes a *GameSituation* object and returns the integer location to which the player should be moved. This result must be one of the options from the *LegalMoves* collection of the *GameSituation* parameter.

* **GameSituation** - An object that represents the current status of the game for a specific player.  The object holds the player's current location on the board, the value of the player's current spin, a collection of legal endpoints that the strategy can chose from, and a list of the locations of all players as of that moment (including the current player).  The locatons of the other players is not currently used in these demos but is made available for [[future opportunities|Opportunities]].


### ChutesAndLadders.GamePlay

### ChutesAndLadders.Strategy.XXXXX
