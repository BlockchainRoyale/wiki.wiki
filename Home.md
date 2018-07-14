# Welcome to the BlockchainRoyale wiki!

## Idea

Idea: Core Wars meets Magic the Gathering meets Battle Royale.

Ethereum contract that allows a group of people that play a winner-take-all game of prefabricated battle steps.

## API

*new_game(money_to_join_threshold)* -> returns game_id

*add_player(game_id, ethereum money down)* -> success on join

*move(direction)*

*pick(object)*

*start_attack(player, hash of actions)* // need both players to execute attack to work

*finish_attack(player, actions)*

*game_state()* -> returns json with full game state

## Actions

*side_step(direction)* 

*turn(direction)*

*move(direction)*

*pick_up(item)*

*run()*
