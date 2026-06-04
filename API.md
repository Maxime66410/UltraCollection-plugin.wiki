# API

UltraCollection exposes a `StatsProvider` interface that decouples stat storage from the plugin itself. Any plugin can implement it and register it as the active backend.

---

## StatsProvider interface

```java
public interface StatsProvider {

    // Core methods (UUID-based)
    int  getStat(UUID uuid, String statId);
    void addStat(UUID uuid, String statId, int amount);
    void setStat(UUID uuid, String statId, int amount);
    void resetStat(UUID uuid, String statId);

    // Default convenience overloads (Player-based)
    default int  getStat(Player player, String statId)              { return getStat(player.getUniqueId(), statId); }
    default void addStat(Player player, String statId, int amount)  { addStat(player.getUniqueId(), statId, amount); }
    default void setStat(Player player, String statId, int amount)  { setStat(player.getUniqueId(), statId, amount); }
    default void resetStat(Player player, String statId)            { resetStat(player.getUniqueId(), statId); }
}
```

**`statId`** is the item key from `Items.yml` (e.g. `"ZOMBIE"`, `"COAL_ORE"`, `"WHEAT"`).

---

## Registering a custom provider

Call `registerStatsProvider()` on the UltraCollection instance, ideally in your plugin's `onEnable` after UltraCollection has loaded.

```java
import org.FurranyStudio.UltraCollection.UltraCollection;
import org.FurranyStudio.UltraCollection.StatsProvider;

public class MyPlugin extends JavaPlugin {

    @Override
    public void onEnable() {
        StatsProvider myProvider = new MyStatsProvider(); // your implementation
        UltraCollection.getInstance().registerStatsProvider(myProvider);
    }
}
```

### Minimal implementation example

```java
public class MyStatsProvider implements StatsProvider {

    private final Map<UUID, Map<String, Integer>> data = new HashMap<>();

    @Override
    public int getStat(UUID uuid, String statId) {
        return data.getOrDefault(uuid, Collections.emptyMap()).getOrDefault(statId, 0);
    }

    @Override
    public void addStat(UUID uuid, String statId, int amount) {
        data.computeIfAbsent(uuid, k -> new HashMap<>())
            .merge(statId, amount, Integer::sum);
    }

    @Override
    public void setStat(UUID uuid, String statId, int amount) {
        data.computeIfAbsent(uuid, k -> new HashMap<>()).put(statId, amount);
    }

    @Override
    public void resetStat(UUID uuid, String statId) {
        data.getOrDefault(uuid, Collections.emptyMap()).remove(statId);
    }
}
```

---

## Default provider

When [UltraTrackStats](https://github.com/Maxime66410/UltraTrackStats-plugin) is present on the server, UltraCollection automatically uses it as the stats provider. No additional configuration is required.

If no provider is registered, the plugin logs a warning on startup and progress is not tracked until a provider is set.

---

## Maven dependency

To compile against UltraCollection, add it as a provided dependency:

```xml
<dependency>
    <groupId>org.FurranyStudio</groupId>
    <artifactId>UltraCollection</artifactId>
    <version>1.0.0</version>
    <scope>provided</scope>
</dependency>
```
