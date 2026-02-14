# JoseBedWars - Complete API Documentation

## Table of Contents
1. [Overview](#overview)
2. [Getting Started](#getting-started)
3. [NPC Customization Events](#npc-customization-events)
4. [Game Events](#game-events)
5. [Arena API](#arena-api)
6. [Team API](#team-api)
7. [Examples](#examples)

---

## Overview

JoseBedWars provides a comprehensive event-based API that allows external plugins to:
- Customize Shop and Upgrade Shop NPCs (for cosmetics systems)
- Listen to game events (kills, deaths, bed breaks, wins, etc.)
- Access arena and team data
- Create addons and extensions

All events are in package: `com.josemarcellio.bedwars.api.events`

---

## Getting Started

### 1. Add JoseBedWars as Dependency

**Maven:**
```xml
<dependency>
    <groupId>com.josemarcellio</groupId>
    <artifactId>JoseBedWars</artifactId>
    <version>1.0.0</version>
    <scope>provided</scope>
</dependency>
```

**plugin.yml:**
```yaml
name: YourPlugin
version: 1.0
depend: [JoseBedWars, Citizens]
```

### 2. Register Event Listener

```java
@Override
public void onEnable() {
    getServer().getPluginManager().registerEvents(
        new YourListener(), 
        this
    );
}
```

---

## NPC Customization Events

These events are specifically designed for cosmetics systems to customize NPC appearance per team.

### ShopNPCSpawnEvent

**When:** Called when Shop NPC is about to spawn for a team
**Cancellable:** Yes

#### Methods

| Method | Return Type | Description |
|--------|-------------|-------------|
| `getArena()` | `Arena` | Get the arena instance |
| `getTeam()` | `Team` | Get the team object |
| `getLocation()` | `Location` | Get NPC spawn location |
| `getNpc()` | `NPC` | Get default NPC that will spawn |
| `setNpc(NPC)` | `void` | Set custom NPC (replaces default) |
| `getDefaultEntityType()` | `EntityType` | Get default entity type from config |
| `getTeamMembers()` | `List<Player>` | Get list of online players in this team |
| `getTeamMemberUUIDs()` | `List<UUID>` | Get list of player UUIDs in this team |
| `getTeamMemberSize()` | `int` | Get number of members in team |
| `getTeamColor()` | `String` | Get team color (RED, BLUE, GREEN, YELLOW) |
| `setCancelled(boolean)` | `void` | Cancel NPC spawn |

#### Example Usage

```java
@EventHandler
public void onShopNPC(ShopNPCSpawnEvent event) {
    // Get team info
    String teamColor = event.getTeamColor();
    List<Player> members = event.getTeamMembers();
    
    if (members.isEmpty()) return;
    
    // Get leader's cosmetic choice from database
    Player leader = members.get(0);
    String skinName = database.getPlayerSkin(leader.getUniqueId());
    
    if (skinName == null) return; // Use default
    
    // Destroy default NPC
    event.getNpc().destroy();
    
    // Create custom NPC
    NPC customNpc = CitizensAPI.getNPCRegistry()
        .createNPC(EntityType.PLAYER, "§e§l" + teamColor + " SHOP");
    
    // Apply skin
    customNpc.getOrAddTrait(SkinTrait.class)
        .setSkinName(skinName);
    
    // Set to event
    event.setNpc(customNpc);
}
```

### UpgradeShopNPCSpawnEvent

**When:** Called when Upgrade Shop NPC is about to spawn for a team
**Cancellable:** Yes

**Methods:** Same as ShopNPCSpawnEvent

#### Example Usage

```java
@EventHandler
public void onUpgradeShopNPC(UpgradeShopNPCSpawnEvent event) {
    // Get team members
    List<Player> members = event.getTeamMembers();
    if (members.isEmpty()) return;
    
    // Use voting system - most popular choice
    Map<String, Integer> votes = new HashMap<>();
    for (Player p : members) {
        String choice = database.getPlayerNPCType(p.getUniqueId());
        votes.put(choice, votes.getOrDefault(choice, 0) + 1);
    }
    
    String mostVoted = votes.entrySet().stream()
        .max(Map.Entry.comparingByValue())
        .map(Map.Entry::getKey)
        .orElse(null);
    
    if (mostVoted == null) return;
    
    // Apply most voted cosmetic
    event.getNpc().destroy();
    
    NPC customNpc = CitizensAPI.getNPCRegistry()
        .createNPC(EntityType.valueOf(mostVoted), "§b§lUPGRADES");
    
    event.setNpc(customNpc);
}
```

### Important Notes

1. **Per-Team Events**: Event fires separately for each team (RED, BLUE, GREEN, YELLOW)
2. **Not Global**: Changes to one team's NPC don't affect other teams
3. **Event Order**: Called BEFORE NPC spawns to world
4. **Destroy Default**: Always destroy default NPC when setting custom NPC
5. **Location**: NPC will spawn at `event.getLocation()` automatically

---

## Game Events

All game events extend Bukkit's `Event` class and are called during gameplay.

### BedBreakEvent

**When:** Player breaks enemy team's bed
**Cancellable:** No

#### Methods

| Method | Return Type | Description |
|--------|-------------|-------------|
| `getPlayer()` | `Player` | Player who broke the bed |
| `getArena()` | `Arena` | Arena instance |
| `getBrokenTeam()` | `Team` | Team whose bed was broken |

#### Example

```java
@EventHandler
public void onBedBreak(BedBreakEvent event) {
    Player breaker = event.getPlayer();
    String teamColor = event.getBrokenTeam().getColor();
    
    // Give rewards
    giveCoins(breaker, 100);
    sendMessage(breaker, "§aYou broke " + teamColor + " team's bed!");
}
```

### KillEvent

**When:** Player kills another player in game
**Cancellable:** No

#### Methods

| Method | Return Type | Description |
|--------|-------------|-------------|
| `getKiller()` | `Player` | Player who got the kill |
| `getVictim()` | `Player` | Player who died |
| `getArena()` | `Arena` | Arena instance |
| `isFinalKill()` | `boolean` | True if victim's bed was destroyed |

#### Example

```java
@EventHandler
public void onKill(KillEvent event) {
    Player killer = event.getKiller();
    boolean finalKill = event.isFinalKill();
    
    if (finalKill) {
        giveCoins(killer, 50);
    } else {
        giveCoins(killer, 10);
    }
}
```

### FinalKillEvent

**When:** Player gets a final kill (victim can't respawn)
**Cancellable:** No

#### Methods

| Method | Return Type | Description |
|--------|-------------|-------------|
| `getKiller()` | `Player` | Player who got final kill |
| `getVictim()` | `Player` | Player who was eliminated |
| `getArena()` | `Arena` | Arena instance |

### DeathEvent

**When:** Player dies in game (any cause)
**Cancellable:** No

#### Methods

| Method | Return Type | Description |
|--------|-------------|-------------|
| `getPlayer()` | `Player` | Player who died |
| `getArena()` | `Arena` | Arena instance |
| `getDeathCause()` | `DeathCause` | Cause of death |
| `getKiller()` | `Player` | Killer (null if environmental) |

#### DeathCause Enum

```java
public enum DeathCause {
    PLAYER_KILL,    // Killed by another player
    FALL,           // Fall damage
    VOID,           // Fell into void
    ENVIRONMENT     // Other causes (lava, fire, etc.)
}
```

### WinEvent

**When:** Team wins the game
**Cancellable:** No

#### Methods

| Method | Return Type | Description |
|--------|-------------|-------------|
| `getArena()` | `Arena` | Arena instance |
| `getWinningTeam()` | `Team` | Team that won |
| `getWinners()` | `List<Player>` | List of winning players |

#### Example

```java
@EventHandler
public void onWin(WinEvent event) {
    for (Player winner : event.getWinners()) {
        giveCoins(winner, 500);
        addWinToStats(winner.getUniqueId());
    }
}
```

### LoseEvent

**When:** Team loses the game
**Cancellable:** No

#### Methods

| Method | Return Type | Description |
|--------|-------------|-------------|
| `getArena()` | `Arena` | Arena instance |
| `getLosingTeam()` | `Team` | Team that lost |
| `getLosers()` | `List<Player>` | List of losing players |

### ShopBuyEvent

**When:** Player buys item from shop
**Cancellable:** Yes

#### Methods

| Method | Return Type | Description |
|--------|-------------|-------------|
| `getPlayer()` | `Player` | Player buying item |
| `getArena()` | `Arena` | Arena instance |
| `getShopItem()` | `ShopItem` | Item being purchased |
| `getPrice()` | `int` | Price of item |
| `getCurrency()` | `Material` | Currency type (IRON_INGOT, etc.) |

### TeamUpgradeEvent

**When:** Team purchases an upgrade
**Cancellable:** Yes

#### Methods

| Method | Return Type | Description |
|--------|-------------|-------------|
| `getPlayer()` | `Player` | Player who bought upgrade |
| `getArena()` | `Arena` | Arena instance |
| `getTeam()` | `Team` | Team getting upgrade |
| `getUpgradeType()` | `UpgradeType` | Type of upgrade |
| `getLevel()` | `int` | New level of upgrade |

#### UpgradeType Enum

```java
public enum UpgradeType {
    SHARPNESS,
    PROTECTION,
    HASTE,
    FORGE
}
```

### GenCollectEvent

**When:** Player collects resource from generator
**Cancellable:** No

#### Methods

| Method | Return Type | Description |
|--------|-------------|-------------|
| `getPlayer()` | `Player` | Player collecting resource |
| `getArena()` | `Arena` | Arena instance |
| `getGeneratorType()` | `GeneratorType` | Type of generator |
| `getAmount()` | `int` | Amount collected |

### BaseEnterEvent

**When:** Player enters enemy base
**Cancellable:** No

#### Methods

| Method | Return Type | Description |
|--------|-------------|-------------|
| `getPlayer()` | `Player` | Player entering base |
| `getArena()` | `Arena` | Arena instance |
| `getBaseTeam()` | `Team` | Team whose base was entered |

---

## Arena API

Access arena information and state.

### Getting Arena

```java
ArenaManager arenaManager = JoseBedWars.getInstance().getArenaManager();

// Get by name
Arena arena = arenaManager.getArena("arena1");

// Get player's arena
Arena playerArena = arenaManager.getPlayerArena(player);
```

### Arena Methods

| Method | Return Type | Description |
|--------|-------------|-------------|
| `getName()` | `String` | Arena name |
| `getGameState()` | `GameState` | Current game state |
| `getPlayers()` | `List<Player>` | All players in arena |
| `getTeams()` | `List<Team>` | All teams in arena |
| `getTeam(TeamColor)` | `Team` | Get specific team |
| `getPlayerTeam(Player)` | `Team` | Get player's team |
| `isInGame(Player)` | `boolean` | Check if player in this arena |

### GameState Enum

```java
public enum GameState {
    WAITING,    // Waiting for players
    STARTING,   // Countdown started
    RUNNING,    // Game in progress
    ENDING      // Game ending
}
```

---

## Team API

Access team information.

### Team Methods

| Method | Return Type | Description |
|--------|-------------|-------------|
| `getColor()` | `String` | Team color name |
| `getTeamColor()` | `TeamColor` | Team color enum |
| `getMembers()` | `List<Player>` | Online team members |
| `getMemberUUIDs()` | `List<UUID>` | All member UUIDs |
| `isBedAlive()` | `boolean` | Is bed still intact |
| `getSize()` | `int` | Number of members |
| `isEliminated()` | `boolean` | Is team eliminated |
| `getUpgradeLevel(UpgradeType)` | `int` | Get upgrade level |

---

## Examples

### Complete Cosmetics Plugin

```java
package com.example.cosmetics;

import com.josemarcellio.bedwars.api.events.*;
import net.citizensnpcs.api.npc.NPC;
import net.citizensnpcs.api.CitizensAPI;
import net.citizensnpcs.trait.SkinTrait;
import org.bukkit.entity.EntityType;
import org.bukkit.entity.Player;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.plugin.java.JavaPlugin;

public class CosmeticsPlugin extends JavaPlugin implements Listener {
    
    private DatabaseManager database;
    
    @Override
    public void onEnable() {
        database = new DatabaseManager(this);
        getServer().getPluginManager().registerEvents(this, this);
        getLogger().info("Cosmetics Plugin Enabled!");
    }
    
    @EventHandler
    public void onShopNPCSpawn(ShopNPCSpawnEvent event) {
        applyCosmetic(event, "SHOP");
    }
    
    @EventHandler
    public void onUpgradeShopNPCSpawn(UpgradeShopNPCSpawnEvent event) {
        applyCosmetic(event, "UPGRADE");
    }
    
    private void applyCosmetic(ShopNPCSpawnEvent event, String npcType) {
        // Get team members
        List<Player> members = event.getTeamMembers();
        if (members.isEmpty()) return;
        
        // Get team leader
        Player leader = members.get(0);
        
        // Get cosmetic from database
        CosmeticData cosmetic = database.getCosmetic(
            leader.getUniqueId(), 
            npcType
        );
        
        if (cosmetic == null) return; // Use default
        
        // Destroy default
        event.getNpc().destroy();
        
        // Create custom NPC
        String displayName = "§e§l" + event.getTeamColor() + " " + npcType;
        NPC customNpc = CitizensAPI.getNPCRegistry()
            .createNPC(cosmetic.getEntityType(), displayName);
        
        // Apply skin if player type
        if (cosmetic.getEntityType() == EntityType.PLAYER) {
            customNpc.getOrAddTrait(SkinTrait.class)
                .setSkinName(cosmetic.getSkinName());
        }
        
        // Set custom NPC
        event.setNpc(customNpc);
    }
    
    @EventHandler
    public void onWin(WinEvent event) {
        // Reward winners with cosmetic currency
        for (Player winner : event.getWinners()) {
            database.addCoins(winner.getUniqueId(), 100);
        }
    }
    
    @EventHandler
    public void onFinalKill(FinalKillEvent event) {
        // Give bonus coins for final kills
        database.addCoins(event.getKiller().getUniqueId(), 25);
    }
}
```

### Stats Tracking Plugin

```java
@EventHandler
public void onKill(KillEvent event) {
    UUID killer = event.getKiller().getUniqueId();
    
    statsDB.increment(killer, "kills");
    
    if (event.isFinalKill()) {
        statsDB.increment(killer, "final_kills");
    }
}

@EventHandler
public void onDeath(DeathEvent event) {
    UUID player = event.getPlayer().getUniqueId();
    statsDB.increment(player, "deaths");
}

@EventHandler
public void onBedBreak(BedBreakEvent event) {
    UUID breaker = event.getPlayer().getUniqueId();
    statsDB.increment(breaker, "beds_broken");
}

@EventHandler
public void onWin(WinEvent event) {
    for (Player winner : event.getWinners()) {
        statsDB.increment(winner.getUniqueId(), "wins");
    }
}
```

### Custom Rewards System

```java
@EventHandler
public void onShopBuy(ShopBuyEvent event) {
    // Track purchases for achievements
    Player player = event.getPlayer();
    String itemName = event.getShopItem().getName();
    
    achievementTracker.trackPurchase(player.getUniqueId(), itemName);
}

@EventHandler
public void onTeamUpgrade(TeamUpgradeEvent event) {
    // Give extra coins to player who bought team upgrade
    Player buyer = event.getPlayer();
    economyManager.addCoins(buyer.getUniqueId(), 50);
}
```

### Per-Team NPC Selection Strategy

```java
// Strategy 1: Team Leader (First Player)
Player leader = event.getTeamMembers().get(0);
String skin = database.getSkin(leader.getUniqueId());

// Strategy 2: Random
List<Player> members = event.getTeamMembers();
Player random = members.get(new Random().nextInt(members.size()));
String skin = database.getSkin(random.getUniqueId());

// Strategy 3: Most Popular Vote
Map<String, Integer> votes = new HashMap<>();
for (Player p : event.getTeamMembers()) {
    String choice = database.getSkin(p.getUniqueId());
    votes.put(choice, votes.getOrDefault(choice, 0) + 1);
}
String mostVoted = votes.entrySet().stream()
    .max(Map.Entry.comparingByValue())
    .map(Map.Entry::getKey)
    .orElse(null);

// Strategy 4: VIP Priority
Player vipPlayer = event.getTeamMembers().stream()
    .filter(p -> p.hasPermission("cosmetics.vip"))
    .findFirst()
    .orElse(event.getTeamMembers().get(0));
String skin = database.getSkin(vipPlayer.getUniqueId());
```

---

## FAQ

### Q: Will changes to one team's NPC affect other teams?
**A:** No, events are fired separately for each team. Changes are isolated.

### Q: Can I cancel NPC spawn?
**A:** Yes, use `event.setCancelled(true)` in ShopNPCSpawnEvent or UpgradeShopNPCSpawnEvent.

### Q: What happens if I don't call `setNpc()`?
**A:** Default NPC from config will spawn normally.

### Q: Do I need to spawn the NPC myself?
**A:** No, just call `event.setNpc()`. The plugin will spawn it at the correct location.

### Q: Can I add holograms to custom NPCs?
**A:** Yes, but you need to add them manually. Default holograms from config only apply to default NPCs.

### Q: Which events are cancellable?
**A:** Only `ShopBuyEvent` and `TeamUpgradeEvent` are cancellable. Game events (kills, deaths, wins) are not.
