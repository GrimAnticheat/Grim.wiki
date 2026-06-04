## Permissions

List of permissions Grim uses.

## Alert permissions

* `grim.alerts` - Receive alerts for violations.
* `grim.brand` - Receive alerts for client brands.
* `grim.verbose` - Receive verbose flag output.

## Bypass and exemption permissions

Use `grim.disabled` for the normal "turn Grim off for this player" case. Use
`grim.exempt` only as a hard kill switch.

| Permission | What it does | Live removal behavior |
| --- | --- | --- |
| `grim.disabled` | Keeps the player tracked, but disables Grim checks, flags, packet modifications, and setbacks for that player. Grim still listens to packets and keeps player state up to date. | Reversible while the player is online. Removing the permission lets Grim resume from the current tracked state. |
| `grim.nosetback` | Prevents Grim from executing setbacks for the player. Checks can still run and flag. | Reversible while the player is online. |
| `grim.nomodifypacket` | Prevents Grim from modifying packets sent by the player. Checks can still run and flag. | Reversible while the player is online. |
| `grim.exempt` | Hard exemption. The player is completely exempt and unregistered from the anticheat. | If the player was already unregistered, removing this permission while they are online requires a reconnect before Grim checks them again. |

### Which one should I use?

Use `grim.disabled` when you want a reversible bypass, for example staff,
testing, or temporarily disabling Grim for a player while keeping their state
ready to resume.

Use `grim.exempt` only if Grim itself must stop touching the player, for example
an emergency workaround for packet parsing issues or another bug that makes
tracking unsafe.

### Per-check bypasses

Per-check permissions such as `grim.exempt.<check>` keep their existing behavior:
they bypass only that check and are reversible while the player is online. The
name is kept for compatibility with existing permission setups.

Per-check setback and packet modification bypasses also use the check name:

* `grim.nosetback.<check>` - Prevents setbacks for one check.
* `grim.nomodifypacket.<check>` - Prevents packet modifications for one check.


## Command permissions
Command permissions can be found on the [command wiki page](https://github.com/GrimAnticheat/Grim/wiki/Commands)

History permissions:

* `grim.history` - Use `/grim history` read commands.
* `grim.history.migrate` - Use `/grim history migrate`.
* `grim.history.copy` - Use `/grim history copy`.
