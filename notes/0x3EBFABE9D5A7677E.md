## lcore-devtools · @zugg-zugg · 2026-12-21

Returns an exertion level from 0 to 1 as a float. Tested in game on build 1.0.2.1, called on the player's own ped every 500 ms over two sessions:

- rises while sprinting (0.49 → 0.84 in one session, 0.01 → 0.19 in the other)
- falls slowly while standing still, down to 0.000 after a long rest
- falls fastest in water

Fits the community name `_GET_PED_SWEAT`; we can't tell sweat from body heat by watching. What makes it reach 1.0 isn't known.

```lua
local sweat = N_0x3ebfabe9d5a7677e(PlayerPedId())  -- 0..1
```
