# Proposal document
## Jordi van Ditmar	student number: 10875875

In this document, a proposal for an android app is done. The app, as of yet called ‘Friendly guess who?’ is in essence a digitalization of the classic game ‘guess who?’, but will be played with mutual Facebook friends instead of made up people. The game will (initially) be played on one device. The app will basically be a representation of the classic game’s playing board. For the app Facebook’s API has to be used, next to that no external sources are necessary.

### Introduction
In the game ‘guess who?’, two players pick a card from a set of cards with fictional cartoon people on them (usually choice out of 24 cards). They then take turns, asking ‘yes or no’ questions to each other. Goal of the game is to be the first one to determine which card the opponent has selected.

In the app, the main idea of this game will be present. A few things will be significantly different, though. The most important change being that the set of people to choose from will not be fictional cartoony images, but a player’s actual Facebook friends. Because of this, more in-depth questions can be asked, since the players don’t only know what the people look like, but also their character, history, funny facts etc. 

### What will the app look like?
The first screen you’ll be prompted with will be a log on screen (see figure 1), as you’ll need to log onto your Facebook account to get to a list of your friends. A screen will pop up where you're asked to select the opponent you're playing with. Then, you’ll see a menu where from you can start the game, read the rules and some info, change the opponent, change the character pool and where there’s room for any future expansion. 
 
![](https://github.com/J0rrr/Friendly_guess_who/blob/master/images/examples.png)

Upon pressing the ‘start game’ button, the app will ask you to select a character (figure 2) (which the other player has to guess). When you've selected one, a confirmation dialog-box will open, to make sure you've actually selected the character you want to be (see figure 3). Once that's done, the game starts and the device should be handed over to the other player. Now, the other player can ask a question and select the characters to be crossed off the list. Upon pressing the 'next turn' button, these characters will actually be removed from the list and the player can ask another question, select more characters etc. etc. (this way the amount of turns can be counted, a sound will be played upon pressing the next turn button to prevent cheating) (see figure 4).

![](https://github.com/J0rrr/Friendly_guess_who/blob/master/images/gameplay%20example%202.png)

Figure 4, example of gameplay
 
It is up to the players to decide whether to play on one or two devices. Playing on one device will result in a less conventional version of the game, where the players don’t take turns asking questions. Instead, two rounds of the game are played: one round where player 1 asks questions about player 2’s identity, and one round where it’s the other way round. In the end, the player who needed the smallest amount of questions (lowest score) to get to the answer, wins.

If the game is played on two devices, two games can be started at the same time. The players both log in, select their opponent, choose their character and then switch phones to start the game. Now the players can take turns asking questions, the player who guesses the right character first, wins.

Note that, although connectivity between the devices will make the app more intuitive/interactive, it is not necessary for the core working of the game. As such, being able to connect the devices is something that will be looked into, but it’s not on the high-priority list. 

### Necessities for the app
An obvious source of data for this app is Facebook. The mutual friends of the two players have to be loaded. Luckily, Facebook has a neat API and a large community using it, so no problems in retrieving this data arise yet. Aside from the Facebook friends, the app is completely standalone in the sense that nothing else is needed to play the game. The game relies completely on the real-life player to player interaction, and the app only needs to function as the games board. This will make the implementation of the app’s features fairly straightforward.

### Programming process
Finally, a description of the most logical programming process will be given here. The app can be decomposed into small parts, which can be implemented and tested one by one. These parts, in the most logical implementation order, are listed below, starting with the minimal requirements for the app:

* The logon screen activity 
* The code handling the retrieval of Facebook’s data
* The ‘select opponent’ selection activity
* The game’s main menu activity
* An activity where the ‘pool of friends’ can be viewed and possibly altered
* An activity where the player(s) can pick who they are in-game ('choose character' activity)
* The gameplay activity
* An activity that is shown after a game is finished

When this is fully implemented and working correctly, the following parts could be implemented:

* A way of connecting two devices, so both players don't have to play on one device
* A leaderboard, showing statistics about finished matches

Below (figure 5) is a sketch of the activities necessary for the app, and their relations to each other.

![](https://github.com/J0rrr/Friendly_guess_who/blob/master/images/IMG_20150216_220136.jpg)

Figure 5, sketch of activities