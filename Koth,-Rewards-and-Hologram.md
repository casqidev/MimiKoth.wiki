Once you have created a koth, a file will be created inside the koths folder with the name you have given it, a series of fairly simple configurations will appear there.

```yaml
name: Koth
mode: POINTS
capture:
  time-seconds: 20
  points-reward: 1
  kill-points: 0
...
```
## Rewards

Also with the reward system, it feels very easy to understand and add any type of commands.

Example:
```yaml
rewards:
  - eco give %player_name% 1000
  - voucher give koth %player_name% 1
  - xp add %player_name% 10 levels
  - give %player_name% diamond 16
  - lp user %player_name% parent addtemp vip 1d
```

## Hologram

Hologram system that will appear when creating your Koth, this can be edited as you wish, supporting hex, RGB colors and whatever you want to put. In addition to that, giving the freedom to deactivate it to use a configuration specific to a Holograms plugin.

Example:
```yaml
hologram:
  enabled: true
  height: 2.0
  lines:
  - '&6&lKOTH %koth%'
  - '&fMode: &e%mode%'
  - '&7Edit this hologram in &fkoth.yml&7.'
  location:
    world: pvp
    x: 10.0
    y: 94.0
    z: 24.5
```