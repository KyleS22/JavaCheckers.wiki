The Checkers game will use a Model View Controller architecture

# Model
The model will contain classes that represent the game state:

![Model Diagram](https://github.com/KyleS22/JavaCheckers/blob/master/doc/Model.png)

## Board
The board will be responsible for holding the active pieces in the game, and moving pieces to different spaces, as well as communicating with the view which spaces are selected or able to be selected.

## Piece
A piece will be responsible for checking its valid moves and keeping track of whether it has become a king.

## Move
A move will be representative of a user's choice to move a piece, in the form of (x,y) coordinates for the pieces start and end spaces.  This will be used to send over the network to update the remote player's board state.

## User
The user will represent the users in-game name and which pieces they are controlling.

# View
The view will contain all GUI classes for the game.

![View Diagram](https://github.com/KyleS22/JavaCheckers/blob/master/doc/View.png)

## LobbyView
The lobby view will be a screen where the user can see other online users, and send and receive invites to games.

## GameView
The game view will be the screen that allows the user to play the game by moving pieces and submitting their moves.

# Controller

The controller will be a class that sits in between the View and the Model to allow them to communicate and to control the logic of the application, as well as dealing with network communication.

![Controller Diagram](https://github.com/KyleS22/JavaCheckers/blob/master/doc/Controller.png)