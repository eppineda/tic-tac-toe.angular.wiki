# Welcome to the tic-tac-toe.angular wiki!

## High-level algorithm
1. visit web page
2. when modal appears, enter your name
3. if another playing is already waiting to play, join that person and start a game
4. if you are the only person waiting, wait, until another player arrives or leave when you get bored

## Game Status is one of 4 possible values
* <code>waiting</code> - game created, but no one has taken a turn yet
* <code>playing</code> - game in play
* <code>win</code> - game ended with a winner
* <code>draw</code> - game ended in a draw

## Firebase schema
Consists of two  kinds of records:
* <code>games</code> - games in session
* <code>waiting</code> - players waiting to play. i expect this will contain, at most, exactly one (1) record, however latencies with the network or, perhaps, firebase itself can result in a list size of greater than one.
![sample firebase records]
(https://github.com/eppineda/tic-tac-toe.angular/blob/master/wiki/firebase.png)