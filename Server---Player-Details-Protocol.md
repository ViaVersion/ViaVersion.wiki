> [!IMPORTANT]  
> This page is currently being updated for the newly added server details protocol.

## Introduction
Starting with ViaVersion 5.3.0, the player details protocol is an optional feature that allows platforms to communicate the native version of players across backend servers.
This enables more accurate version-specific handling on backend servers for plugins like anti-cheats. The current implementation supports Velocity (and BungeeCord), 
sending a player's native version to backend servers automatically.

## Payload structure
**ViaVersion installed on a Velocity/Bungee proxy**: 
`vv:proxy_details`

**Players using ViaFabric/ViaForge mods and joining the server**:
`vv:mod_details`

**Payload structure**:
```json
{
  "platformName": "Velocity",
  "platformVersion": "3.1.2",
  "version": 760,
  "versionName": "1.19.4"
}
```

**platformName**: The name of the software/platform.

**platformVersion**: The version of the proxy/platform.

**version**: The numeric protocol version of the player.

**versionName**: The readable version name of the player’s client.

## How to use this API as a plugin developer?

> [!CAUTION]
> **Please be aware that custom payload data can of course spoofed by players**. The `vv:proxy_details` channel **is only validated when ViaVersion is present on the proxy**.
> If such spoofing can cause issues on your end, add a configuration to your plugin and have the custom payload listeners **disabled by default**.

```java
import com.google.gson.Gson;
import com.google.gson.JsonObject;
import org.bukkit.entity.Player;
import org.bukkit.plugin.java.JavaPlugin;
import org.bukkit.plugin.messaging.PluginMessageListener;

// Small without error handling
public class ExamplePlugin extends JavaPlugin implements PluginMessageListener {

  private static final String CHANNEL = "vv:proxy_details";
  private static final Gson GSON = new Gson();

  @Override
  public void onEnable() {
    this.getServer().getMessenger().registerIncomingPluginChannel(this, CHANNEL, this);
  }

  @Override
  public void onDisable() {
    this.getServer().getMessenger().unregisterIncomingPluginChannel(this);
  }

  @Override
  public void onPluginMessageReceived(String channel, Player player, byte[] bytes) {
    if (!channel.equals(CHANNEL)) {
      return;
    }
    
    final JsonObject payload = GSON.fromJson(new String(bytes), JsonObject.class);
    final int version = payload.get("version").getAsInt();
    // Store into a custom player object
  }
}
```