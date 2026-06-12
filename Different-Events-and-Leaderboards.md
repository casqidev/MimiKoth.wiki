### Capture
Capture mode is the classic Koth Mode. One player dominates the area. If they hold the zone until the timer ends, they win.

Example:
```yaml
mode: CAPTURE
capture:
  time-seconds: 300
  points-reward: 5
  kill-points: 0
```

### Points
Points mode gives temporary event points to players inside the Koth. At the end, the top players win. Winners receive permanent points equal to their event score.

Example:
```yaml
mode: POINTS
points-event:
  duration-seconds: 600
  interval-seconds: 30
  points-per-interval: 1
  kill-points: 2
```

### King
King mode is a score race. Players earn points while inside the zone. The first player to reach the target wins. If time ends first, the highest score wins.

Example:
```yaml
mode: KING
king-event:
  duration-seconds: 600
  interval-seconds: 30
  points-per-interval: 1
  kill-points: 2
  target-points: 25
  transfer-points-on-kill: true
```

# Leaderboards Holograms

MimiKoth includes placeholders compatible with leaderboard plugins and hologram plugins, allowing you to create top player holograms based on KOTH statistics.

## Requirements

* PlaceholderAPI
* AJLeaderboards
* A hologram plugin of your choice

## Available Statistics

You can create leaderboards for:

* Points
* Wins
* Participations
* Kills
* Deaths

## Example Hologram

```yaml
- ' &#FDE49E🗡 &#FEB941&lᴛᴏᴘ &f| &#FEB941&lᴍɪᴍɪᴋᴏᴛʜ &#FDE49E🗡'
- ''
- '&fPlayers with the best stats with MimiKoth.'
- ''
- '&#FEB941#1 %mimikoth_top_points_1_name% &a→ &6%mimikoth_top_points_1_points% &fPoints'
- '&#FDE49E#1 &f%mimikoth_top_wins_1_name% &a→ &#FDE49E%mimikoth_top_wins_1_value% &fWins'
- '&#FDE49E#1 &f%mimikoth_top_participations_1_name% &a→ &#FDE49E%mimikoth_top_participations_1_value% &fParticipations'
- '&#FDE49E#1 &f%mimikoth_top_kills_1_name% &a→ &#FDE49E%mimikoth_top_kills_1_value% &fKills'
- '&#FDE49E#1 &f%mimikoth_top_deaths_1_name% &a→ &#FDE49E%mimikoth_top_deaths_1_value% &fDeaths'
- '&f'
```

## Top Positions

To display different positions, simply replace the number in the placeholder.

Examples:

```text
%mimikoth_top_points_1_name%
%mimikoth_top_points_2_name%
%mimikoth_top_points_3_name%

%mimikoth_top_wins_1_name%
%mimikoth_top_wins_2_name%
%mimikoth_top_wins_3_name%
```

## Available Placeholders

### Points

```text
%mimikoth_top_points_<position>_name%
%mimikoth_top_points_<position>_points%
```

### Wins

```text
%mimikoth_top_wins_<position>_name%
%mimikoth_top_wins_<position>_value%
```

### Participations

```text
%mimikoth_top_participations_<position>_name%
%mimikoth_top_participations_<position>_value%
```

### Kills

```text
%mimikoth_top_kills_<position>_name%
%mimikoth_top_kills_<position>_value%
```

### Deaths

```text
%mimikoth_top_deaths_<position>_name%
%mimikoth_top_deaths_<position>_value%
```

## Notes

* Leaderboards are automatically updated by AJLeaderboards.
* Placeholders can be used in holograms, scoreboards, tab lists, chat formats and any plugin supporting PlaceholderAPI.
* Make sure PlaceholderAPI and AJLeaderboards are installed and working correctly before creating leaderboard holograms.
