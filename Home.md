# FLy With Us Game
Android Programming Final Project
## Introduction
Fly With Us Game is a game that depicts an old man flying an airplane to shoot bullets to destroy giant birds that intend to invade the earth. The game has a lot of features; however, in this exercise newcomers are required to implement 2 states:
1. State Menu
2. State in-game
## State Menu
### Mockup
![image](https://user-images.githubusercontent.com/68813160/160273184-4d3f9d2a-ea29-439e-aeae-3c6d03cc48ce.png)
(Figure 1 State menu)
### Specification
1. When the user opens the application, the Status menu is displayed with the 2D music pre-installed in the game.
2. Users can customize the sound and bullets on/off by clicking the sound icon in the lower-left corner of the screen.
3. When the user clicks the Play, the game will switch to State in-game (Figure 2 State in-game)
4. When the user clicks the Quit, the game will be closed and send one notification (Figure 3 After quitting the game and getting a notification)
5. Highscore: will update the highest score achieved by the user. Each giant bird destroyed will be counted as 1 point
## State in-game
### Mockup
![image](https://user-images.githubusercontent.com/68813160/160274411-b49213c6-59ab-4ea3-9f50-5b8806af93a7.png)
(Figure 2 State in-game)
### Specification
1. The user will move the character by pressing and dragging up/down on the left corner of the screen
2. The user will be able to shoot bullets if they click on the right corner of the screen.
3. After the user lets the giant birds fly over the left side of the game screen, the game will be counted as a loss and return to the State Menu. The score will be updated immediately if it is the highest score recorded by the game.

![image](https://user-images.githubusercontent.com/68813160/160276334-ad4a97ca-77a1-4916-a088-5346ccad1b67.png)

(Figure 3 After quitting the game and getting a notification)