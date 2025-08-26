# Developer API
- You can find the latest API version on [repo.grim.ac](https://repo.grim.ac/#/) or look in the [build.gradle.kts](https://github.com/GrimAnticheat/Grim/blob/2.0/build.gradle.kts) of Grim.
- API source code can be found on it's [github](https://github.com/[GrimAnticheat/GrimAPI](https://github.com/GrimAnticheat/GrimAPI)).

## Setup

### Gradle
```Kotlin
repositories {
    maven {
        name = "grimacSnapshots"
        url = uri("https://repo.grim.ac/snapshots")
    }
}
```
```Kotlin
dependencies {
    // replace <VERSION> with api version
    compileOnly 'ac.grim.grimac:GrimAPI:<VERSION>'
}
```

### Maven:
```XML
<repository>
    <id>grimac-snapshots</id>
    <name>GrimAC Repository</name>
    <url>https://repo.grim.ac/snapshots</url>
</repository>
```
```XML
<!-- replace <VERSION> with api version -->
<dependency>
    <groupId>ac.grim.grimac</groupId>
    <artifactId>GrimAPI</artifactId>
    <version>VERSION</version>
</dependency>
```

Ensure that your plugin depends on `GrimAC` in your plugin.yml.
```yaml
softdepend:
  - GrimAC
```

### Example usage

You can retrieve an instance of the API implementation using Bukkit's service provider whenever your plugin starts.
```Java
public class TestPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        // check if GrimAC is loaded
        if (Bukkit.getPluginManager().isPluginEnabled("GrimAC")) {
            // create a GrimPlugin instance from this plugin
            GrimPlugin plugin = new BasicGrimPlugin(
                    this.getLogger(),
                    this.getDataFolder(),
                    this.getDescription().getVersion(),
                    this.getDescription().getDescription(),
                    this.getDescription().getAuthors()
            );
            // get the provider
            RegisteredServiceProvider<GrimAbstractAPI> provider = Bukkit.getServicesManager().getRegistration(GrimAbstractAPI.class);
            if (provider != null) {
                GrimAbstractAPI api = provider.getProvider();
                // use the event bus to subscribe to FlagEvent
                api.getEventBus().subscribe(plugin, FlagEvent.class, event -> {
                    // broadcast to all players when a player flags a check
                    Bukkit.broadcast(Component.text(
                            event.getPlayer().getName() + " flagged " + event.getCheck().getCheckName()));
                });
            }
        }
    }
}
```

### Registering variables

You can use the API to register variables you can use within the configuration files of Grim.

```Java
// get a instance of the API
GrimAbstractAPI api = getInstance();

// registers a variable based on the user
api.registerVariable("%keep_alive_ping%", user -> user.getKeepAlivePing() + "");

// registers a static variable
api.registerVariable("%server%", user -> "Server Name");
```

### Player features

You can use the FeatureManager to enable specific features per player that persist between reloads.

```java
// example method to enable experimental checks for a player
    public void enableExperimentalChecks(Player player, GrimAbstractAPI api) {
        GrimUser user = api.getGrimUser(player);
        if (user == null) return;
        if (user.getFeatureManager().setFeatureState("ExperimentalChecks", FeatureState.ENABLED)) {
            player.sendMessage("Experimental checks enabled");
        } else {
            player.sendMessage("Failed to enable experimental checks");
        }
    }
```
