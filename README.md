# Bounce-Back-PLC-&-HMI-Code
Hello!
This is the code current version for the PLC and HMI section of the Bounce Back senior project the Northeast Robotics & Automation class of 2027 are creating. I've listed the PLC program in the .RSS File, this is the main code I am presenting. I have also listed the .CCWARC file for the HMI if you want to see that as well. Both of these files are also viewable in their listed PDF's in their entirety, as well as some handpicked highlight sections for each of these files.

Basically everything here that you see was made in my ~220 hours of working on this project so far. The only things not made by me is most of the "Game Seq" subroutine in the PLC code is by team member Gabriel, HMI maintenance screen designs were inspired by Claude AI then modified by me, some of the "PI Link" subroutine rungs had help from Claude in it too, and another team member Antonio also helped a with the HMI design though what he did do was later edited by me.

## How Bounce Back Works
Before starting a game, players can browse the game rules or check the leaderboard through the HMI. To begin, the player will eventually swipe their game card using a planned card reader. Since the card reader hasn't been implemented yet, its function is currently replaced by the Request Ball pushbutton (PB). Pressing it sends the player to the HMI keyboard screen, where they can enter their name. Once they finish typing and click "Enter," the game officially begins, and the HMI switches to the Game Start screen.

A ball is then sent floating toward the player, whose objective is to throw it into one of the 10 cups at the end of the playfield. To request another ball, the player must press the Request Ball PB and wait for it to float back up to them.

As the player reaches certain score thresholds, their level increases by one. With each level, the difficulty increases, along with the number of points awarded for scoring in an individual cup. Currently, the cup rotation speed is the only difficulty adjustment, although additional mechanics are planned to make the game more challenging.

The game ends when the timer runs out. The HMI then displays a Game Over screen with the player's final statistics. If their score is high enough, their name and score will be added to the leaderboard.

To play another round, the player simply swipes their card again!
