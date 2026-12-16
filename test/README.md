# Test plugin

`w3s_verify.sp` adds server commands that test War3Source on a server with bots. It is not part of the package.

    spcomp64 test/w3s_verify.sp -iaddons/sourcemod/scripting -iaddons/sourcemod/scripting/W3SIncs -ow3s_verify.smx

Server setup for `w3t_matrix`, `w3t_items` and `w3t_kill` (one T bot, one CT bot, frozen):

    sv_cheats 1; bot_quota 2; bot_join_after_player 0; mp_roundtime 9; mp_freezetime 0
    war3_bots_use_races 0; war3_bots_buy_items 0; war3_bots_scramble_on_round 0; mp_restartgame 1
    bot_stop 1

| Command | What it does |
|---|---|
| `w3t_status` | Race, level, skills, XP, gold, health, speed, gravity and alpha of every player |
| `w3t_races` | Loaded races and their skills |
| `w3t_matrix [first] [last] [hits]` | For each race at max level: the T bot with the race hits the CT bot (damage dealt, heal, effects), then the reverse (damage taken, damage returned), then the ultimate and the ability are used on the CT bot standing in front |
| `w3t_items [first] [last] [hits]` | Same for each shop item, bought through the normal purchase event |
| `w3t_cmds` | Every War3Source chat command typed by a bot, with and without `!`, then every item of the menu it opened |
| `w3t_kill [race] [kills]` | The T bot kills the CT bot: XP, gold and level after each kill |
| `w3t_set <client> <race> <level> <xp> <gold>` | Sets a player's data (to test saving and loading) |

Every test prints the number of new lines in SourceMod's error log.

Hits are 1.05 seconds apart: War3Source scales proc chances by the time since the attacker's last hit. Hits go
through the damage hooks (`SDKHooks_TakeDamage` with `bypassHooks` false) with a different impact point each time,
because War3Source ignores an `OnTakeDamage` call identical to the previous one. The shooter's health is read one
hit later, since some skills act after a delay (thorns: 0.1 s).

## Results (CS:S 2025, SourceMod 1.12.0.7259)

- 22 races, 17 shop items, 34 chat commands: no error.
- 8 minutes with 10 bots, races and levels scrambled every round, items, ultimates: no error.
- XP saved and loaded with SQLite: race, level, XP, gold and skills.

## Results (CS:S build 11345315, update of December 15, 2026)

Metamod:Source 1.12.0-dev+1231. 32-bit server with SourceMod 1.12.0.7266 and its `ClanTagOffset` set to 35 (see
INSTALLATION.md, "Requirements"), package built with 1.12.0.7266; 64-bit server (`srcds_run_64`) with SourceMod
1.13.0.7509 x64, package built with 1.13.0.7509. Same results on both:

- 22 races at max level, 17 shop items and 34 chat commands: no error during the tests. On 64-bit, one error was
  logged right after the race test: `w3t_matrix` removes the races when it ends, while Luna's Eclipse was still
  firing, and Eclipse does not stop when its caster loses the race ("bad race 0", `War3Source_028_Luna.sp`). This
  does not depend on the server: it can happen whenever the caster's race changes during an Eclipse.
- A game with 10 bots, races and items, XP x4 (5 minutes on 32-bit, 3 on 64-bit): XP and gold for the bots,
  level-ups with their skill point (seen on 32-bit); no SourceMod error, no crash. `w3t_kill`, on both: 100 XP and 2
  gold per kill, levels 0 to 3.
- War3Source creates its tables in SourceMod's local SQLite database.
- Checked on a bot with a separate test plugin: `CS_RespawnPlayer`, `CS_DropWeapon`, `CS_SetClientClanTag` and
  `CS_GetClientClanTag`.
