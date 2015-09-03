# Welcome to the tic-tac-toe.angular wiki!

## High-level algorithm
1. visit web page
2. when modal appears, enter your name
3. if another playing is already waiting to play, join that person and start a game
4. if you are the only person waiting, wait, until another player arrives or leave when you get bored

## Game Status is one of 3 possible values
* <code>waiting</code>
* <code>playing</code>
* <code>win</code>
* <code>draw</code>

## Firebase schema
Consists of two  kinds of records:
* <code>games</code> - games in session
* <code>waiting</code> - players waiting to play. i expect this will contain, at most, exactly one (1) record, but who knows how the game will behave under load.
