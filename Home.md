# About MimiKoth
MimiKoth is a fully configurable KOTH (King of the Hill) plugin designed for Paper servers.

Originally, MimiKoth was developed exclusively for my own Minecraft network. The goal was to create a KOTH system that was flexible, performant, easy to configure, and capable of supporting different playstyles and server types. Over time, the plugin evolved far beyond its original purpose, gaining multiple game modes, advanced scheduling, database support, integrations, and many quality-of-life features.

Although the network it was originally created for is no longer online, I decided to continue developing and releasing MimiKoth for the community. Instead of letting the project disappear, I wanted server owners and developers to benefit from the work that had already been invested into it.

Today, MimiKoth aims to provide a modern and highly customizable KOTH experience while remaining lightweight, reliable, and easy to use. Whether you're running a small community server or a large network, the plugin is designed to adapt to your needs through extensive configuration options and modular features.

# Overview
MimiKoth is a modern King of the Hill plugin for Paper servers. It provides configurable KOTH arenas, multiple event types, rewards, scoreboards, BossBars, holograms, scheduler support, player statistics, a points shop, DiscordSRV announcements, and flexible storage.

# Compatible Versions
Supported target:

- Paper 1.20 - 1.26.x
(For now it is only for paper, support for other software will be added soon)

# Features
- Designed exclusively for Paper servers.
- Supports Paper 1.20.x through the latest supported versions.
- Intended long-term compatibility with future Paper releases.
- Multiple KOTH game modes:
  - Capture
  - King
  - Points
- Unlimited KOTH arenas.
- Individual configuration files for every KOTH.
- Region selection wand.
- Built-in scheduler system.
- Fully configurable rewards.
- Fully configurable points system.
- Optional points shop.
- Optional scoreboard system.
- Optional BossBar support.
- Optional native TextDisplay holograms.
- DiscordSRV integration.
- PlaceholderAPI support.
- Multiple storage providers:
  - YAML
  - SQLite
  - MySQL
  - MariaDB
- Public developer API.
- Custom Bukkit events.
- bStats metrics integration.
- Modular architecture with optional features.
- Extensive configuration options.
- Performance-focused design.
- Suitable for both small servers and large networks.

# Core Features

### Capture Mode
Players must remain inside the capture zone until the capture progress is completed.

### King Mode
Players earn points while maintaining control of the hill.

### Points Mode
Players accumulate points over time, with rewards distributed to the top positions.

### Scheduler
Automatically start KOTH events at specific dates and times.

### Shop
Allow players to spend earned points on configurable rewards.

### DiscordSRV
Broadcast KOTH events directly to Discord.

### Developer API
Integrate MimiKoth with custom plugins using the public API and events.

# Developer API
MimiKoth provides a public API designed for developers who want to integrate their plugins with MimiKoth.
The API allows access to KOTH data, player statistics, active events, and event listeners without interacting with MimiKoth's internal implementation.

## Getting Started
Access the API through:

```java
MimiKothAPI api = MimiKothAPI.get();
```

## Methods
```java
MimiKothAPI.get().getKoth("spawn");
MimiKothAPI.get().getAllKoths();
MimiKothAPI.get().getActiveKoths();
MimiKothAPI.get().startKoth("spawn");
MimiKothAPI.get().stopKoth("spawn");
MimiKothAPI.get().getPlayerPoints(player);
```

## Events
- KothStartEvent
- KothEndEvent
- KothCancelEvent
- KothCaptureStartEvent
- KothCaptureStopEvent
- KothCaptureCompleteEvent
- KothKingChangeEvent
- KothPointsGainEvent
- KothRewardGiveEvent

## Example Listener
```java
@EventHandler
public void onKothStart(KothStartEvent event) {

    String kothName = event.getKoth().getName();

    Bukkit.broadcastMessage(
        "KOTH Started: " + kothName
    );
}
```