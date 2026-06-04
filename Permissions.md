## Permissions

List of permissions Grim uses.

## Alert permissions

* `grim.alerts` - Receive alerts for violations.
* `grim.brand` - Receive alerts for client brands.
* `grim.verbose` - Receive verbose flag output.

## Bypass permissions

If you just want to turn Grim off for a player, use `grim.disabled`.

* `grim.disabled` - Disables Grim checks for the player, but keeps tracking
  their state. The player should not flag, be setback, or have packets cancelled
  by Grim checks. Removing this permission works while the player is online.
* `grim.exempt` - Hard exemption. Grim stops tracking the player and unregisters
  them from the anticheat. This saves Grim from keeping that player's tracking
  state, but removing the permission while they are online may require the
  player to rejoin before Grim checks them again. Use this as an emergency kill
  switch if Grim is causing packet or tracking problems for a player.
* `grim.nosetback` - Grim can still check, alert, and punish the player, but
  will not teleport/setback them to correct movement.
* `grim.nomodifypacket` - Grim can still check, alert, and punish the player, but will
  not cancel or modify their packets. This can affect things like impossible
  hits, inventory actions such as clicks or open/close order, block
  placing/breaking, chat/exploit packets, vehicle/elytra actions, and
  timer/crash packet cancellation.

## Per-check bypass permissions

Use these when you only want to bypass one check instead of all of Grim.

* `grim.exempt.<check>` - Disables one check for the player. Removing this
  permission works while the player is online.
* `grim.nosetback.<check>` - Stops setbacks for one check.
* `grim.nomodifypacket.<check>` - Stops packet cancellation/modification for one
  check.


## Command permissions
Command permissions can be found on the [command wiki page](https://github.com/GrimAnticheat/Grim/wiki/Commands)

History permissions:

* `grim.history` - Use `/grim history` read commands.
* `grim.history.migrate` - Use `/grim history migrate`.
* `grim.history.copy` - Use `/grim history copy`.
