# MatchManager Core

If you need some explaination about gamemodes settings, you can find it here: https://wiki.trackmania.io/en/dedicated-server/Usage/OfficialGameModesSettings

## Admin Commands:

### //matchstart

Start the match

### //matchstop

Interrupts the game

### //matchrecover

Start a match with giving the right number of points to the players of a previous match. The order of the maps and the number of rounds are not yet managed, it will have to be done manually.

Run the command to have the explanations.

### //matchendround

End the current round without counting it (won't add the points of people who have finished the map).

### //matchendwu

Will interrupt the warmup and skip all other on the map.

### //matchsetpoints

**Usage:** //matchsetpoints [player or team] [number of points]

Sets the points to a player or a team.

You can use the id of the team (0 and 1), the default name of the team (Blue and Red), the login or the nickname of a player.

### //matchpause or //pause

**Usage:** //matchpause [time]

End the current round without counting it, start a break with the set time.

If [time] is empty, it will be the one defined in the configuration, if it's 0, it will be unlimited.

### //matchendpause or //endpause

Will interrupt the pause.

## User Commands:

### /pause

If allowed in the configuration, this will automatically start a pause after the round, and will remain for the time set.

### /ready

become ready (or not)
