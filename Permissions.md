## Permissions

List of permissions Grim uses.

## Alert permissions

* `grim.alerts` - Receive alerts for violations.
* `grim.brand` - Receive alerts for client brands.
* `grim.verbose` - Receive verbose flag output.

## Bypass and exemption permissions

* `grim.disabled` - Disables Grim for the player, but keeps tracking them.
  Removing this permission works while the player is online.
* `grim.exempt` - Completely exempts and unregisters the player from Grim. This
  uses less tracking memory, but removing it while the player is online requires
  them to rejoin before Grim checks them again.
* `grim.nosetback` - Prevents Grim from sending setback/teleport corrections.
  Grim can still check, alert, and punish the player.
* `grim.nomodifypacket` - Prevents Grim from cancelling or modifying packets.
  Grim can still check, alert, and punish the player. This affects things like
  hits, inventory actions, block placing/breaking, chat/exploit packets,
  vehicle/elytra actions, and timer/crash packet cancellation.

## Per-check bypass and exemption permissions

* `grim.exempt.<check>` - Disables one check for the player. Removing this
  permission works while the player is online.
* `grim.nosetback.<check>` - Prevents setbacks for one check.
* `grim.nomodifypacket.<check>` - Prevents packet cancellation/modification for
  one check.

## What should I use?

* Use `grim.disabled` to turn Grim off for a player temporarily.
* Use `grim.exempt` only when Grim should stop tracking the player completely,
  such as an emergency workaround for packet/tracking problems.
* Use per-check permissions when only one check needs to be bypassed.


## Command permissions
Command permissions can be found on the [command wiki page](https://github.com/GrimAnticheat/Grim/wiki/Commands)

History permissions:

* `grim.history` - Use `/grim history` read commands.
* `grim.history.migrate` - Use `/grim history migrate`.
* `grim.history.copy` - Use `/grim history copy`.
