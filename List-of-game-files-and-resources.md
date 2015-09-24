Models: 

It is the folder that contains all the classes that are used in the controllers. We first describe the models in the game:


AIHardPlayer.vb:
 


it is a type of player. This AI will know directions of ships  when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destroy all around tiles that have been hit.


BattleShipsGame.vb:


It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.


Direction.vb:


The direction the ship can be oriented: left/right, up/down


IseaGrid.vb:


It defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.


Player.vb:


Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attack.


ResultOfAttack: the result of an attack : Hit, Miss, Destroyed etc.


SeaGrid.vb:


It is the grid upon which the ships are deployed.


SeaGridAdapter.vb:


It allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.


Ship.vb:


A Ship has all the details about itself. For example the shipname, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.


Shipname.vb:


The names of all the ships: Battleship, submarine, Tug etc.


Tile.vb


Tile knows its location on the grid, if it is a ship and if it has been  shot before.


TileView.vb


The values that are visable for a given tile: Sea, Miss, Ship etc.


Controllers: 


The program starts in the GameLogic. It calls necessary controllers that use the models and game logics to proceed in the game. Here is the description of the files:


GameLogic.vb:


It is the main program that runs first. It repeatedly handle user input and draw the screen until the game is not closed.


GameController.vb:


It is directly called by the GameLogic. It  reads key and mouse input and converts these into actions for the game to perform. The actions performed depend upon the state of the game. It is responsible for controlling the game, managing user input, and displaying the current state of the game. It stops listening to the old game once a new game is started. It completes the deployment phase of the game and switches to the battle mode (Discovering state). It calls different controllers.


MenuController.vb:


it handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu. It has methods that determine if the mouse is over one of the button in the main menu. If a button has been clicked, it performs the associated action.



DeploymentController.vb:


It controls the players actions during the deployment phase. It provides function that selects ships, deploy ships, change directions. 


EndingGameController.vb:


It is responsible for managing the interactions at the end of a game. It calls the HighScoreControler based on input. It draws the loser or winner.


HighScoreController.vb:


It saves high scores in a text file. It loads previous high scores, draws a new high score and add player name with high scores.



GameState.vb:


It describes the states of the game. Such states are viewing the main menu, viewing the game menu, viewing high score, changing settings, deploying ships, locating other ships and ending game.


GameResources.vb:


It sets the fonts of displaying text, background image, different button images, ships images, explosion images and sound effects such as hit, win, loose, error. It loads these resources from the resource folder.


UtilityFunctions.vb: 


This includes a number of utility methods for drawing and interacting with the Mouse. For example, it has a method called "IsMouseInRectangle", that checks whether the current position is inside of a rectangle. The "DrawCustomField" method Draws a small field, showing the attacks made and the locations of the player's ships.