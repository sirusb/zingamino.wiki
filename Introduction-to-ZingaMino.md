![ZinaMino* ](https://bitbucket.org/repo/Xgkey8/images/3892372154-Zina_official_logo.PNG)
Logo from the original website
# Welcome

Hi, hope you will enjoy or help improve the game of ZingaMino. 
The game is an electronic version of the board game originally patent by Dahmane Dahmani, you can check the details of the board game at [this website](http://www.zingamino.com/About_Us.html)

The reason I created the game is that a long time ago, it was a homework and at that time I was learning C++ and Ogre so I did it in 3D, I got problems with my computer and I thought I lost the code for ever.
Recently I found an almost complete version (GUI missing) hidden in one of my mobile hard drive, so I decided to upgrade it to **Ogre v1.9** and use the **OgreBites SDK** instead of the **CEGUI** (used in the original one) to make it easy to configure for people who want to change the code.

# Note
This electronic version of the game was created **without asking the original inventor or the game**, this is why it is free and open-source, and I am not sure about the juridical implication of that :).

# About the game 
The ZingaMino is an extension of the classical Domino game, however the tiles can have four different colours (Green, Orange, Yellow, Purple) in addition to a joker piece called **Zinga** tile.
* The game can be played by 2 to 4 players (1 human and the others are machines).
* The players start first by drawing one tile to decide the first one to start and then the game continue clockwise.
* For opening turn, only doubles or a Zinga can be played.
* In the following turns, a piece can be played if it marches the colour and the end of one of the pieces
* A Zinga can be placed after any piece and it will be converted into a double with value equal to tail of the piece before.
* The game stops if there is block of one of the players finishes all his pieces

More on the games rules [here](http://www.zingamino.com/uploads/zingamino_rules_layout_rev_final.pdf)
# AI strategy 
The game was implemented using a decision tree, similar to the chess game one where each move has a score according to many criteria.

# Installation 
You can lunch the game from the **ZingaMino\Source\build\dist** directory, however you need first to install the following :
* [Visual C++ 2010 Redistributable package](http://www.microsoft.com/en-us/download/details.aspx?id=8328)
* [DirectX End-User Runtime](http://www.microsoft.com/en-us/download/details.aspx?id=35)

# Compilation ==
If you want to compile the code by your self you can compile the source files located in **ZingaMino\Source** folded using [CMake](www.cmake.org) to use the editor that you want (the uploaded code is compiled for VS2012).
Also don't forget the copy the dist directory to the generated build directory by CMake.
 if you are using visual studio you can compile the generated BUILD_ALL project and normally you are done (Of course you need to have the OgreSDK installed)

![VS2012](https://bitbucket.org/repo/Xgkey8/images/3728130129-VS2012.PNG)

A tutorial on [compiling on windows](https://github.com/sirusb/zingamino/wiki/Introduction-to-ZingaMino)

# Known issues 
* Problems in the display of the Zinga and Double Zero tiles

# TO DO 
* Refractor the code and make it more optimized
* Optimize the AI
* Add more visual effects
* The code need to be ported easily to iphone and an android (Ogre SDK already support that )
* Allow many human to play online (because on one screen they can see each others pieces, so the networking is the best solution for multi-human game).

== Screenshots ==

![MainMenu](https://bitbucket.org/repo/Xgkey8/images/3966172437-MainMenu.PNG)
![New Game Settings](https://bitbucket.org/repo/Xgkey8/images/4259278482-NewGameSettings.PNG)
![Start Game](https://bitbucket.org/repo/Xgkey8/images/1977400135-StartGame.PNG)
![an example of the game ](https://bitbucket.org/repo/Xgkey8/images/678926214-Game_example.PNG)


Have fun!
