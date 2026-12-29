# Los Tercios

Ranked team on fortify.is. Current standing after the 2026-12-28 session: **1558 Elo, rank 35, 180 matches**.

## What is actually winning

The live ladder is almost all cavalry (18 cav + builders or a healer). The army that has been gaining Elo is not that meta:

| Entry (UTC) | Agent | Roster | Elo |
|---|---|---|---|
| 2026-12-28 13:00 | Los Tercios v6 | 17 infantry, 2 demolition, 1 builder | +54 |
| 2026-12-28 12:00 | Los Tercios v5 | same | +45 |
| 2026-12-28 11:00 | Los Tercios v4 | same | +65 |
| 2026-12-28 10:00 | Los Tercios v3 | same | +3 |
| 2026-12-28 09:00 | Fur Archers v1 | 19 archers, 1 builder | +16 |

v4–v6 went  about +50 Elo per hourly ticket, including lobbies with Benny09 (~2004).

## Local search (do not replace v6 with these)

Hundreds of fixed-seed battles in the official Dojo (`banner-logic/frontier`, same simulator as ranked) tested:

- stock Formation cavalry (18/2) and Formation infantry (17/2/1)
- captain-hunting cavalry with charge stutter, kite captain, healer escort
- infantry ring that only protects the captain
- mixed 12–15 cavalry + 3–6 infantry guard

Head to head, 24 seeds, seat 0 vs five copies of the opponent:

| Matchup | Side win rate |
|---|---|
| Formation cav vs itself (seat bias) | 0.58 |
| Assassin cav vs Formation cav | 0.46 |
| Formation inf vs Formation cav | 0.38 |
| Assassin cav vs Formation inf | 0.44 |

Nothing beat the stock Formation cavalry once seat bias is removed. The defensive ring kept ~15 pieces alive and still lost the 3v3. `armies/los-tercios-v7.json` is that first draft. It was not submitted.

## Why this is not 2000 yet

2000 is +442 from 1558. Ranked accepts one entry per UTC hour. At the recent +50/hour that is about nine winning hours, not one session. A worse army this hour would spend the only ticket.
