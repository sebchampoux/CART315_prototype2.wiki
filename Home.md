# Design journal

## Design Questions
For my second prototype, I decided to create a simplified version of Mario Party, one of my favorite games ever.  More precisely I attempted to recreate the basic behaviors of the board game:
* Have a board with different spaces which exhibit different behavior on pass/land
* Have a player that can hit a die and walk around the board
* Have a star space, where the player can buy a star given that s/he has enough money

My prototype successfully answers all of these questions, as each of these functionalities is implemented.

If I was to push the game forward as my final project, I would do the following:
* Polish the game experience (fix some scripting stuff, more feedback to make clear what's going on in the game)
* Add human or AI powered opponents
* Make a more extensive (and "cute") board and add more spaces with different behaviors

## Questions for playtesters
* Is it clear what's going on?
* Do you think that being prompted for buying a star, instead of automatically buying one, would be better?
* Would adding a number of turns to a game (instead of going to infinity like now) be beneficial to the experience?
* Do you have any suggestions for new spaces to add to the board?
* Any other feedback, if you have some, is welcome!

# Playtest

## Notes from playtesting

General feedback, by question:

> Is it clear what's going on?

This prototype suffers from one of the same flaws of my first prototype.  I created a game that was very familiar to me (Blackjack in P1, Mario Party here) and I didn't explain sufficiently how to play.  Therefore, players that knew the game immediately understood how to play, whereas those that didn't, not so much.  There is also not enough retroaction from the game to the player in general.  Such as, there is no feedback of game events when the player passes or lands on the different spaces, so you can only guess them by looking at the coins and stars count in the player HUD.

> Do you think that being prompted for buying a star, instead of automatically buying one, would be better?

The answer here was unanimously yes.  Doing so would give the player more sense of control over his game, and it would also contribute to solve problem #1: if the player is prompted to buy a star, and has to make a conscious decision about it, it makes the event very obvious.  It also clarifies the condition to buying a star (cost of 20 coins).

> Would adding a number of turns to a game (instead of going to infinity like now) be beneficial to the experience?

Yes here also.  Right now there is a goal (buying stars) but no pressure to attain it, as there is no ending condition and no constraints such a time limit.  This makes the game somewhat pointless.  Adding a number of turns, and perhaps a specific goal like a number of stars to earn within this timeframe, would make the game more engaging.

> Do you have any suggestions for new spaces to add to the board?

I got several good suggestions:
* Special items (like the orbs in the real Mario Party)
* More negative spaces (lose a star, move backward)
* Double your amount of stars
* Traps (such as stop the turn)
* Small minigames
* A space that teleports the player elsewhere on the map
All good ideas that could be implemented with an orb system, similar to the one in MP 6 & 7.  If I was to push this game forward I would definitely add a few of these, and add retroaction to each space so that the board events are clear :) .

> Other general feedback

Other suggestions I received were, add other players, make the die more random (right now it is somewhat predictable), and styling the game instead of the bland board I have now.

## Results analysis

The main issue of this prototype, similarly to P1, was the lack of retroaction from the game.  The actions triggered by the different spaces were not obvious at all, nor were the conditions for getting a star.  Playtesters unfamiliar with Mario Party also commented that the controls were not obvious, despite the short instructions I added in the game.  This would be the main problem I would fix if I was to push this prototype further.

Apart from that, the feedback I received mostly concerned extending the game to make it more complete.  The list of things to work on includes: adding more types of spaces, adding traps, adding special items, and adding scenery to make the board more aesthetically pleasing.