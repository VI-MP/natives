## lcore-devtools · @zugg-zugg · 2026-12-21

The catalog name `GET_TIME_SINCE_LAST_DEATH` is right. Tested in game on build 1.0.2.1 over two sessions, read every 500 ms (our probe passed the player's ped, which the native ignores):

- returns milliseconds of game time and counts up about 1,000 per second
- slows during the death slow-motion, so it follows game time rather than real time
- resets to near 0 once per death, after the fatal hit and before the player is back on their feet (both deaths)

Whether reconnecting or reloading the character also resets it hasn't been tested.

```lua
local ms = GetTimeSinceLastDeath()
```
