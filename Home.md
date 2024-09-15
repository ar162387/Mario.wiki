## Overview

This project is a Mario-inspired game built using a client-server architecture.

The game provides a 2D platform experience, with fundamental features such as character movement, jumping, defeating enemies, collision detection, health management and score incremental mechanism.

![Screenshot 2024-09-14 at 2.23.08 PM.png](uploads/a408c367664382ad815f570474bf9bd7/Screenshot_2024-09-14_at_2.23.08_PM.png){width="649" height="649"}ll

![Screenshot 2024-09-15 at 3.16.03 PM.png](uploads/f12b9c647fe52c0d3f6ea19639251ac1/Screenshot_2024-09-15_at_3.16.03_PM.png){width="1222" height="723"}

![Screenshot 2024-09-15 at 2.59.18 PM.png](uploads/f12fa11a496b40de4b155276fb6a0978/Screenshot_2024-09-15_at_2.59.18_PM.png){width="669" height="417"}


## Gameplay Demo

This video demonstrates the level progression. 


![Level_Progression](uploads/b22303688d22232a3b6dbc97232df015/Level_Progression.mp4)

This video demonstrates the game over screen.


![Game_Over](uploads/4afc1d544beb79722e131882a80e42ac/Game_Over.mp4)

## Issues

#28[ -](https://gitlab.une.edu.au/cosc220-2024/classproject/-/issues/28 "Mario style minigame") #28+

#73 - #73+

#130 - #130+

#151 - #151+

#193 - #193+

#453 - #453+

#467 - #467+

#468 - #468+

#492 - #492+

#499 - #499+

#506 - #506+

#509 - #509+

#510 - #510+

#511 - #511+

#512 - #512+

#513 - #513+

## User Stories

As a player, I want to guide the hero through a series of obstacles and enemies so that I can experience a sense of accomplishment and enjoy the character’s heroic journey. 

As a player, I want to have health points that are decremented in the event of collision with an enemy so that I know how many collisions I can take before being defeated.

As a player, I want to increment my health points by collecting vegetable sprites so that I can restore the health points lost in collisions. 

## Core Components Summary

#### Server Side:

1. **MarioServer**

   The MarioServer holds MarioGames. It creates new game sessions when players join. It's supposed to handle multiple players (had it been implemented).
2. **MarioGame**

   MarioGame handles game state, player actions, enemies and herbs management, and command processing. It continually updates the game and sends the updated state to the clients for rendering.
3. **Player**

   The Player class represents the player's character in the game, with properties like position, direction, and health. I handles character rendering and updating the position based on input received from the client.
4. **Enemy**:

   This class represents an enemy in the game. Handles the movement, rendering, and collision state of the enemy. It affects the player in the event of collision.
5. **GameState**

   An enum that manages the different states of the game. The states are MAIN_MANU, PLAYING, PAUSED, and GAME_OVER. Each state dictates the behaviour of the game.
6. **CollisionDetection**

   The CollisionDetection class handles detecting:
   * Collisions between the player and enemies. in the event of a collision with an enemy, it decreases player health by 1.
   * Collection of herbs (collisions between player and herbs): In the event of a herb being collected, it increases the player health by 1.
   * Top collisions between player and enemy (defeat enemy): In the event of top collisions being detected (player jumping on top of the enemy), player's score is increased by 25.
7. **Herb**

   The Herb class represent a health increasing item that players can collect. It handles the movement, collision, and state of the herb. The herbs were implemented to drop from the sky at random intervals. 

#### Client Side:

1. **MarioClient**

   The MarioClient class handles the communication between the game client and the server. It sends commands such as movement or jumps to the server and receives updates on the game state. It also initialises the game instance and manages player input.
2. **Game**

   The Game class handles user input (via the client), and updates the game state based on information received from the server. It's where most of the game mechanics are managed, including player movement, score tracking, and health management. It also manages a list of enemies and controls their behaviour.
3. **MarioMainMenu**

   This class creates and displays the main menu screen for the Mario game. The menu has the following options:
   * How to play: This option will display instructions on how to play the Mario game.
   * Play Game: This is the play game button that will start the game on the server.
   * Achievements: This option will take the user to the achievements panel.
4. **Enemy**

   The Enemy class represents a lightweight version of the server-side Enemy. It is used for rendering and basic state tracking.
5. **Player**

   The Player class represents the player character in the Mario UI. It handles rendering and updating the player's position based on data received from the server.
6. **Herb**

   The Herb class represent a health increasing item that players can collect. It handles the movement, collision, and state of the herb.
7. **GameOver**

   The GameOver class creates and display the game over panel with a red background and buttons panel. It is displayed when the player's health depletes to zero, and it gives the player the options to either restart the game or return to the main menu.
8. **YouWon**

   Creates and display the "You Won" panel with a background image, labels, and buttons.

   It is displayed when a player wins the game (after completion of 5 successful waves), and provides the player with a thank-you message, game credits and options to either restart the game or return to the main menu.

## Design Patterns

The following design patterns were identified in the Mario-style minigame code. 

#### Singleton Pattern

Singleton is a creational design pattern where a class has only one instance. 

The _MarioServer_ class acts as a singleton since it has only one instance to manage _MarioGames_.

#### Observer Pattern

Observer is a behavioural design pattern that defines a subscription mechanism to notify multiple objects about any events that happened to the object they are observing. 

The _MarioGame_ class could be seen as an example of the observer pattern given that when the player state changes (e.g., player moves or jumps) and the client needs to be updated, it generates a _RenderingPackage_, notifying the client of the changes.

Likewise, the _MarioClient_ class acts as an observer of the server. It receives commands from the server to then update the player state accordingly. 

#### Command Pattern

Command is a behavioural design pattern that turns a request into a stand-alone object that contains all information about the request.

The communication between MarioClient and MarioServer can be considered a variant of the Command Pattern given that player commands are encapsulated in a Json object and then sent to the server as a command package. 

#### State Pattern

Sate is a behavioural design pattern that allows an object to alter its behaviour when its internal state changes.

We’ve implemented a variant of the state pattern by using an enumerator that represents the various states that the game can be in. The _currentState variable in the Game_ class controls the game flow, switching between different states (_PLAYING, PAUSED, GAME_OVER_). The behaviour of the game changes depending on its state, such as displaying the game over screen when the game is over. 



./gradlew client:run --args="localhost:41234"  --quiet
./gradlew server:run --args="41234"  