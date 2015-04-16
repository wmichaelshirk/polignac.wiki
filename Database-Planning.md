# Mission Statement:
the database will persist all necessary information to maintain the state of a game in progress, to recreate in-progress games from the start, and retain cumulative scores over time.

# Use cases:
* maintain list of users
* let users join a table
* let 3 users at a table commence a game.
* let a user retreive the present state
* let a user retrieve a history of the present game

# Ouput Document:
    East deals
    East:
    ♠ K 7
    ♡ Q J 
    ♢ J 8
    ♣ K Q A T
    
    West:
    ♠ A 9 8
    ♡ K 9
    ♢ K Q 9 
    ♣ J 9

    South:
    ♠ Q J T
    ♡ A T 8
    ♢ A T
    ♣ 8 7
    
    No capot.
    West leads.
             1   2   3
    1  W    A♠  T♠  K♠*
    2  E    7♠  9♠  Q♠* 
    3  S    A♡  Q♡  K♡*
    4  W    8♠  J♠* J♡  (S: 3)
    5  S    T♡* J♢  9♡  (S: 1)
    6  S    A♢  8♢  K♢*
    7  W    9♢  T♢* K♣
    8  S    8♡* Q♣  Q♢
    9  S    8♣  A♣* 9♣
    10 E    T♣  J♣* 7♣  (W: 1)
    
    Hand Scores
    E   W   S
    0   1   4
    
    Game Scores
    E   W   S
    0   1   4
    
    West deals
    ...


# Actors:
User (in general)
* Update name/avatar
* View scores/rank
* Whisper other users
* Ignore other users

Participant-at-table
* Sit at game, if open
* message table

Player-in-game
* Get up from table (abandon game)
* Be notified of state change
* recreate game (if reconnecting)
* Play/bid/etc, if your turn
* Vote to kick (if unresponsive)