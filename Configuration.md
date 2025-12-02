# Configuration

*Not all config settings are listed. You can find a full list [here](https://github.com/GrimAnticheat/Grim/blob/2.0/common/src/main/resources/config/en.yml)*.

## Config settings

How long should players have until we kick them for not responding to transactions in seconds.
```yaml
max-transaction-time: 60
```

Grim sometimes cancels illegal packets such as with timer, after X packets in a second are cancelled, they are kicked.
```yaml
packet-spam-threshold: 100
```

Enables experimental checks that may not be stable.
```yaml
experimental-checks: false
```

