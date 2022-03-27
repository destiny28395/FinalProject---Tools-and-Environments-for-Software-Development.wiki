![image](https://user-images.githubusercontent.com/68813160/160276625-5607c4e7-fb27-4cca-ace9-2d17f5cac125.png)

We proceed to build classes with function and method are the most important methods in the game, without them there would be nothing. We have all 10 classes built into the game:
* Class GameView and GameActivity are considered the &quot;pile-line&quot; component of the game, game changes will be updated and redrawn in each iteration.
*  Class Bird, Background, Bullet, Fight is used to create the Bird. Background, Bullet, and old-fashioned fighter pilot in the game.
*  Class MyNotification and Reminder are used to create notifications in the game.
*  Class MyService is used to create Music in the game.
*  Class MainActivity and AndroidManifest.xml are the &quot;heart&quot; components of the game used to operate notification, database, and service through the MyNotification class, MyService class, and DataHandler class and run the game with GameView Class.