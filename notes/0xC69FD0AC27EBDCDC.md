## speedometer · @ctrq-bra · 2026-12-20

Despite its name, this returns the engine's speed in RPM, not the "enveff" scale of GTA V.

```lua
local rpm = GetVehicleEnveffScale(vehicle)
if rpm < 0 then rpm = 0 end -- -1.0: the game found no engine data
```

Tested in game (build 1.0.2.1), one car, one reading a second for about a minute:

- Engine idling, car stopped: exactly `1000.0` in every reading.
- Car stopped, throttle pressed: up to exactly `7000.0`, which looks like that engine's limit, with the speed still at 0.
- Driving: RPM divided by km/h gathers around the same values each time the car is in that range (about 94 and about 63), as it does in a fixed gear.

Read in the game's code: it takes a value from each engine of the vehicle, multiplies it by 9.549296 (60 / 2π, radians
per second to RPM) and returns the average. It returns `-1.0` when the vehicle or its engine data is not found; that
case was not seen in game.

The lead came from VISE's research (letilav0/VISE, `docs/re-deep/vehicle-paints-cosmetics-1.0.2.1.md`).

Local only: it reads state.
