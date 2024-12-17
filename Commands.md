## Commands

> [!NOTE]
> `<>` means argument is required & `[]` means argument is optional

## General commands
| Command                   | Permission    | Description                                                               |
| --------------------------| ------------- | ---------------------------------------------                             |
| /grim help                | grim.help     | Shows a list of commands and descriptions
| /grim alerts              | grim.alerts   | Toggles receiving alert violations
| /grim profile <player>    | grim.profile  | Shows information about a player, such as client version and sensitivity
| /grim reload              | grim.reload   | Reloads all config files, this also resets all online violations
| /grim spectate <player>   | grim.spectate | Go into spectator and teleport to the player
| /grim stopspectating      | grim.spectate | Return to your original position and leave spectator
| /grim verbose             | grim.verbose  | Show every flag, without a buffer
| /grim log <0-255>         | grim.log      | Upload a debug log for a prediction flag

## Debug commands
| Command                     | Permission        | Description                                                               |
| ----------------------------| ------------------| ---------------------------------------------                             |
| /grim debug <player>        | grim.debug        | Toggles prediction output
| /grim consoledebug <player> | grim.consoledebug | Toggles prediction output into console
| /grim sendalert <message>   | grim.sendalert    | Internal command to send alert, useful for testing who has permission to see alerts

## Prediction output format
* P: Prediction - The best movement that grim thinks was possible as close to actual movement
* A: Actual - The actual movement that the client sent to the server
* O: Offset - The distance between the predicted and actual movement