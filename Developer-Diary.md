# GAA Air Hockey
## Mobile Application Development Project
### Cathal Butler | G00346889

### Week 5 - 7th October 2019


### Week 6 - 14th October 2019
Added player moments that allows the player to use a mouse to move the player pusher around the pitch. The script allows me to add it to one of the player team objects.


### Week 8 - 28th October 2019
Added barriers around the pitch to stop the puck going outside of it. Added a bounce material to all barriers so the puck will bounce off it and act as it would in a normal game of air hockey.

A boundary holder is also added as it needs to stop the player pusher having the effect of bouncing off the barriers as that's not how it should act in the game. This is achieved by setting the player pusher "body type" to "Kinematic." Then adding a boundary holder that stops the player pusher going out of bounds.

### Week 9 - 4th November 2019
Script Implementations

* Implemented the AI script for the opponent player. 
   - Note: When I first put it together and linked it to the AI pusher I had an issue were the AI pusher would lock onto the puck so every time the puck moved the AI pusher moved with it. In a real-world, that's not how the game would be played it it was air hockey. This would give an unfair advantage to the AI player making it impossible to win agent it. To overcome the problem, I had to set an offset of 1 second before the AI push would move towards the pusher. This method worked a charm and now knowing that I can do this it will help if I decide with the gamer developer to make the AI progressively harder.<br><br>
  `// Making the Ai move the distance of movement speed over the course of 1 second.`<br>
        `// This stops the AI pusher jumping stright to the puck.`<br>
        `rb.MovePosition(Vector2.MoveTowards(rb.position, targetPosition,`<br>
                                            `movementSpeed * Time.fixedDeltaTime));`<br>
* Boundry Script, this is used when setting the playing boundary holder for the player and AI Player. This script ties in with player and AI movement scripts so they are set correctly once the game starts 


### Week 10 - 11th November 2019
Script Implementations
* Puck Script that is used to detect when the player or AI Player has scored a goal, this will then updated the score of for the player that scored and reset the puck into the center of the pitch.
* Score Script that will be used with the puck script to update the scores of the players on the score canvas in-game. 

UI Implementations
* Score Canvas that allows the player to see their score during a game.

Once one of the players score 5 goals, the game will display an end game menu with restart functionality to allow the player to play another game.

* Added background color and border to the source canvas

### Week 11 - 18th November 2019
Script Implementations & Updates
* UI Manager Script that handles the behavior of the in-game canvases
  - Restart canvas now using this script.
  - Score canvas also now using this script
* Updated Score script for getting and setting score values.

### Week 12 - 25th November 2019
Added main menu that the place will first land on when the game is started. 

* Play -> Start a game playing against AI
* Settings -> Allow users to change the audio level of in-game sounds
* Quit -> Allow the user to exit the game

Added in-game pause menu that allows the user to pause a game in progress. Menu controls

* Resume -> Resume a current game in progress
* Restart -> Restart a game complete, player scores and puck reset  
* Quit -> Exit the game to the main menu

UI Implementations:
* Added background color and border the in-game pause menu.
* Added GAA logo in the center of the pitch
* Added Pause button inside the score canvas

Following the design document iv made some minor changes listed below that I have discussed with the creator Andreas and he has agreed with them. 

Changelog: 
* GAA logo at the top of the main menu scene is now .png image with no white background so it blends in with the background color.
* Start button is changed to Play
* Settings button that will allow the user to change the audio level of sounds in the game.
* Buttons styles have been changed to rectangles, this may be changed again in the future.
* When play is pressed a game will start instantly. Removal of the submenu in the game design after play is pressed

### Week 13 - 2nd December 2019 
Script Implementations & Updates
* Static class that allows setting of team sprite the user picked in the main menu. This will be used to render the correct sprite for that team when the game starts.
* Menu Manager script that is used to start a game or kill the application.
* Sprite Renderer is now used to render the sprite of the team that the user picked in the main menu.
  - This means when the game starts the player pusher will be the team they picked.
* A random team for the AI player is picked when a game starts.

UI Implementations:
* Added a canvas that allows the user to pick a team before they enter a game.
* Team name that the user picked is now displayed beside their score in-game.
* Scaling for canvases now added for pc, still needs work for mobile.
  NOTE: I feel the in-game design will need a big change if I am able to get the game scaled well on mobile devices.

Following the design document iv made some big changes listed below that I have discussed with the creator Andreas and he has agreed with them. As the game is mainly developed for mobile here is what has changed.

Changelog:
* Team name and score have been changed to now display on the side of the pitch that player is on.
* Pause button has been placed in the top left cover on the game. This location suits best as it will not interfere with the players playing area nor will it interfere with the AI player.
* Pause menu now displays buttons in the center of the screen.
* Restart menu (once a game ends from a player scoring 5 goals) now displays in the center of the screen
* Added Settings menu for audio in the in-game pause menu. 
* Added splash screen
* Added icon, used the puck asset provided in the assets by designer  



Audio Implementations:
* Added main menu music. The GAA Sunday theme music which can be found [here](https://www.youtube.com/watch?v=JfhnDlxvdM8)
* In-game settings for audio that the player can access and adjust when they pause the game.
* Added background crowd audio to the game. This can be found [here](https://www.mediafire.com/file/8ep19h3o6s8z28n/soccer_stadium_crowd_reaction_SoundEffectsFactory.wav/file).



### Week 14 - 9th December 2019
## Final week 



