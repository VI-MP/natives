## cash-probe · @Schnuble · 2026-12-22

Reads the cash amount set on an object. On GTA VI build 1.0.2.1, a fresh cash envelope, cash register and traffic cone each returned `-1`. After a successful call to `N_0xbbbabb267446647a`, each returned the amount we wrote. A result of `-1` does not rule out a later write or predict the default payout.

Inspection of the same build showed that a failed entity type check can also return `0`. Treat zero as ambiguous unless the entity has been validated. A positive result alone does not establish that the player can collect the cash.

Local read. This call does not change the object or the player's balance.
