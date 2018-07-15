# Welcome to the BlockChainRoyale wiki!

## Idea

Idea: Core Wars meets Magic the Gathering meets Battle Royale.

Ethereum contract that allows a group of people that play a winner-take-all game of prefabricated battle steps.

- Battle Steps are limited

- World Map shrinking at real time speed (Rooms 'die' at a certain time - if player is in a 'dead' room then they lose the game?)

- Each world map tile is a small tiled room for player 1v1 battles which are turn based

- There is a time limit for player to take their turn -- if player has not taken their turn in the battle room by a certain time limit, their moves will be randomized (or they leave the room?)

- Collision with certain tiles in the battle room? Battle room limited to 5x5 tiles -- Shrinks as turns pass in the room (solves issue of room being too large for players to encounter each other)

- Within the Battle Room, player spawns on a random tile

## API

*new_game(money_to_join_threshold)* -> returns game_id

*add_player(game_id, ethereum money down)* -> success on join

*move(direction)*

*pick(object)*

*start_attack(player, hash of actions)* // need both players to execute attack to work

*finish_attack(player, actions)*

*game_state()* -> returns json with full game state

## Actions

*side_step(direction_LR)* 

*back_step()*

*turn(direction_LR)*

*turn_direction_of_OPP()* // only succeeds if opponent is at the same column or row -- takes 2 turns

*move(direction_UDLR)*

*pick_up(item)*

*attack(weapon)*

*run()* // only succeeds if you are at the edge after 1/2 turns -- you lose your special items to your opponent if you run!

*shield()* // cannot defend against Bomb/Grenade

## Weapons

1. Sword (Range: 1 tile in front) // every player automatically has this weapon, all other weapons must be picked up

2. Bow (Range: 2 tiles in front)

3. Shield(Block Physical Attack -- cannot avoid magic or bomb)

Note: There are rare items to trade on the marketplace that spawn at a 1% chance. (example: Magic Staff -- hits 1-2 range, Bomb hits multiple squares, Shield that blocks 2 sides)

## Questionable Possibilities

- All players die? What happens? 
Example: If all players are within the dead zone and no one survives.
*Possibility: Read the block chain and split the pot between all the players who died after the last 'shrink'*

## Tutorial (Incomplete) 

*Tutorial:*
To win the game and the pool of crypto-currency, your aim is to survive as the last player in the map. As you move through the battle rooms in the world map, other players will also be moving at their own pace through the rooms as well. The time limit in the top right corner represents the amount of time left slowly running out before the area in the world map shrinks! Darkened tiles represent the incoming ‘dead’ zone and if you find yourself caught in the incoming dead zone when the time limit runs out, it will have become a part of the true dead zone! Once you’ve entered the true dead zone, you can never come back. You’ll have lost the game. 
When two players enter a battle room at the same time, that’s when the real fun begins… You have 3 moves to play. You can choose from the actions list under the 3 slots available for your actions. Be aware some actions will take more turns than others. During the first turn, your characters spawn point will be randomized. The two characters will each take turns simultaneously, and one character making the correct combination of moves to hit their opponent once will win the battle. There is a chance that a randomized weapon will be laying in the center of the battleground. Once you move onto the block and pick it up, you can hold onto the item. However, should you ever decide to run away from the battle, you will drop any of the items that you have picked up! 
If more than two players try to enter a square, the move will be invalid and 
