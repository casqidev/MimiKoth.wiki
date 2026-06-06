## Different types of events for Koth.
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
  top-winners: 3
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
```