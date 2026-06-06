## Scheduler
The scheduler is configured in `scheduler.yml`.
You can configure how many koths will start on those days, in addition to setting it to start on certain days at certain times.

Daily example:
```yaml
events:
  daily-koth:
    enabled: true
    koth: spawn
    days: [MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY]
    times:
      - "18:00"
```

Every 5 hours:
```yaml
events:
  every-five-hours:
    enabled: true
    koths: [spawn, mine]
    interval-hours: 5
```

Every few days:
```yaml
  example-two-days:
    enabled: false
    koths: [spawn, pvp]
    days: [WEDNESDAY, SATURDAY]
    times:
      - "19:30"
```