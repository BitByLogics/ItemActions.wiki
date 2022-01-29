# General Information
Actions are a very powerful and dynamic way of adding usefulness to your items. These are defined in the configuration under an item.   
The syntax is as follows: `IDENTIFIER:ARG1|ARG2`

## Actions
Action Identifier | Description | Syntax | Example
----------------- | ----------- | ------ | -------
ADD_POTION_EFFECT | Add a potion effect to the player | ADD_POTION_EFFECT:\<TYPE>\|\<DURATION>\|\<AMPLIFIER>\|\<AMBIENT>\|\<PARTICLES> | ADD_POTION_EFFECT:speed\|1000000\|3\|true\|true
REMOVE_POTION_EFFECT | Remove a potion effect from the player | REMOVE_POTION_EFFECT:\<TYPE> | REMOVE_POTION_EFFECT:SPEED
NEGATE_FALL_DAMAGE | Prevents fall damage while equipped | NEGATE_FALL_DAMAGE | NEGATE_FALL_DAMAGE
SEND_MESSAGE | Send the player a message | SEND_MESSAGE:\<MESSAGE> | SEND_MESSAGE:Hi! Nice
PLAY_SOUND | Play a sound to the player | PLAY_SOUND:\<SOUND> | PLAY_SOUND:ENTITY_PLAYER_LEVELUP
RUN_COMMAND | Run a command as the player | RUN_COMMAND:\<COMMAND> | RUN_COMMAND:say Hi
RUN_CONSOLE_COMMAND | Run a command as the console | RUN_CONSOLE_COMMAND:\<COMMAND> | RUN_CONSOLE_COMMAND:say %player% exploded
