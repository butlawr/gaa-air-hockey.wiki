# GAA Air Hockey
## Mobile Application Development Project
### Cathal Butler | G00346889

### Week 5 - 7th October 2019


### Week 6 - 14th October 2019


### Week 7 - 21st October 2019


### Week 8 - 28th October 2019
Added barriers around the pitch to stop the puck going outside of it. Added a bounce material to all barriers so the puck will bounce off it and act as it would in a normal game of air hockey.

A boundary holder is also added as it needs to stop the player pusher having the effect of bouncing off the barriers as that's not how it should act in the game. This is achieved by setting the player pusher "body type" to "Kinematic." Then adding a boundary holder that stops the player pusher going out of bounds.

### Week 9 - 4th November 2019
Implemented the AI script for the opponent player. When I first put it together and linked it to the AI pusher I had an issue were the AI pusher would lock onto the puck so every time the puck moved the AI pusher moved with it. In a real-world, that's not how the game would be played it it was air hockey. This would give an unfair advantage to the AI player making it impossible to win agent it.

To overcome the problem, I had to set an offset of 1 second before the AI push would move towards the pusher. This method worked a charm and now knowing that I can do this it will help if I decide with the gamer developer to make the AI progressively harder.<br><br>
  `// Making the Ai move the distance of movement speed over the course of 1 second.`<br>
        `// This stops the AI pusher jumping stright to the puck.`<br>
        `rb.MovePosition(Vector2.MoveTowards(rb.position, targetPosition,`<br>
                                            `movementSpeed * Time.fixedDeltaTime));`<br>
### Week 10 - 11th November 2019
Implemented scoring to the game so when a player scores the score script will update the canvas text. Once a player scores the puck is reset back into the middle of the pitch.

Once one of the players score 5 goals, the game will display an end game menu with restart functionality to allow the player to play another game.

* Added background color and border to the source canvas

### Week 11 - 18th November 2019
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

### Week 12 - 25th November 2019

### Week 13 - 2nd December 2019 

### Week 14 - 9th December 2019
## Final week 



