# Functions

## Customization API

Functions which allow you to create your own "sub-mods" for the Murder Mystery gametype. 

| Name | Description |
| --- | --- |
| <code>**MM.AddLang**(*string* index, *table* lang)</code> | Add a translation into MM. <code>index</code> is usually a 2 or 3 characters long name of the language. For example `"EN"` shows that the language is English. <code>table</code> is the translation data itself. The format of the <code>table</code> can be found [here](../LUA/TEXT/EN.LUA).<br>*Note:* Index should be all characters **UPPERCASE** otherwise it won't be accesible! |
| <code>**MM.LoadSuspenseTracks**()</code> | (Re)loads the table of Suspense music tracks, from which the random Suspense Track will be chosen (unless the map specifies its own track). It scans for the music lumps named as `MMSUS#`, where `#` is the hexadecimal number from 0 to F.<br>*Note:* This function automatically executes when a new add-on is added to SRB2. |
| <code>**MM.LoadShowdownTracks**()</code> | (Re)loads the table of Showdown Duel music tracks, from which the random Showdown Track will be chosen (unless the map specifies its own track). It scans for the music lumps named as `MMSHD#`, where `#` is the hexadecimal number from 0 to F.<br>*Note:* This function automatically executes when a new add-on is added to SRB2. |

## Main logic functions

These are the functions that are used in the main game logic script:

| Name | Return value | Description |
| --- | --- | --- |
| <code>**MM.InitPlayer**(*player_t* player)</code> | nil | Initialize the <code>player.mm</code> table with some MM userdata for the player. |
| <code>**MM.AssignRoles**()</code> | nil | The main role assigner function. Called durring `MapLoad` hook and when another player joins the game with a single player online.<br>Iterates through all players and gives them the role of  **Murderer**, **Sheriff** or **Civilian** randomly. Then it tells the assigned role to each player personally. |
| <code>**MM.GetRoleMultiplier**()</code> | nil | Get the number of the required role duplicates. It is primarily used in <code>**MM_AssignRoles()**</code> to understand how many players should share **Murderer** or **Sheriff** roles. It is also used to adjust the map timelimit when a level starts. |
| <code>**MM.PlayerCount**([*int* role])</code> | *int* | Get the total number of players online. If the <code>role</code> is specified return the total number of players who have the <code>role</code>. |
| <code>**MM.PlayersAlive**()</code> | *int* | Get the number of players who are still alive (aren't spectators). |
| <code>**MM.SpawnSHREMD**(*int* x, *int* y, *int* z, [*int* timezone])</code> | nil | Spawn the Sheriff's Emerald at (x, y, z) position. <code>timezone</code> argument is optional and is used only to get the timezone the Emerald was spawned in. |
| <code>**MM.ChatprintGlobal**(*string* message_id, * var)</code> | nil | Works similarly to <code>**chatprint**()</code> but prints the message in player's language. Unlike <code>**chatprint**()</code> this function can print only the messages available in the multilingual <code>MM.text</code> table. Possible values for the arguments of this function are shown below in the [Constants](#constants) section (`WIN_*` constants). |
| <code>**MM.TeammatesCount**(*player_t* player)</code> | *int* | Returns the number of teammates the player has.<br>*Note:* Do not use this function for Civilians as they are technically not in a team. |
| <code>**MM.AreTeammates**(*player_t* player1, *player_t* player2)</code> | *boolean* | Compares if <code>player1</code> and <code>player2</code> are in the same team (Murderer team, Sheriff/Hero team).<br>*Note*: For Civilians this functions returns `false` because such team does not exist in the game. |
| <code>**MM.KillPlayerByPlayer**(*mobj_t* player, [*mobj_t* attacker])</code> | nil | Kill <code>player</code> by making him *DEAD*. <code>attacker</code> is a player who killed the <code>player</code>, it is used to print the killer's name for the <code>player</code>. If the <code>attacker</code> is not specified the killer's name is `"your stupidity"` instead.<br>*Note:* Both <code>player</code> and <code>attacker</code> arguments have to be `mobj_t`! |
| <code>**MM.KillPlayerByHazard**(*mobj_t* player, [*bool* spawnBody])</code> | nil | Similar to <code>MM_KillPlayer()</code> but is used to kill by the level hazard (crusher, death pit, drown). Set <code>spawnBody</code> to `true` to also spawn the dead body (does not spawn one by default).<br>*Note:* <code>player</code> argument has to be `mobj_t`! |
| <code>**MM.HitTeammate**(*player_t* victim, *player_t* attacker)</code> | nil | Make <code>victim</code> being hit by a teammate <code>attacker</code>. This function prints personal messages to both <code>victim</code> and <code>attacker</code> to let them know that they are in one team and they should not hit each other next time. |
| <code>**MM.EndRound**(*int* win, * var, [*int* winreason])</code> | nil | Finish the round. <code>w</code> specifies the winner, possible values are: 0 - Tie, 1 - Murderers, 2 - Civilians (Sheriffs, Heros & Civilians). <code>winreason</code> is optional but can be one of the `WIN_*` constants. |
| <code>**MM.StartSuspenseMusic**()</code> | *boolean* | Starts the Suspense music and returns `true` if there are no Sheriffs and no Heroes alive but one Civilian with at least one Sheriff's Emerald dropped. |
| <code>**MM.StartShowdownMusic**()</code> | *boolean* | Starts one of the Showdown Duel tunes and returns `true` if there are no Civilians in the game.|
| <code>**MM.StartFlashFX**(*player_t* player, *int* duration, [*int* color])</code> | nil | Initiate a fullscreen flash/spark visual effect for a specific player. <code>Duration</code> is the duration time of the effect's animation frame (animation has 10 frames in total). <code>color</code> sets the color of the effect, when this argument is not given the color will be set to white by default. |
| <code>**MM.SetRandomInnoAs**(*int* role, *int* message)</code> | nil | Similar to <code>**MM_AssignRoles()**</code> but works for only for Civilians. In some gameplay situations, there has to be a replacement of the player with some important <code>role</code> and this function selects random Civilian to give the <code>role</code> to it. Any of the `ROLE_*` constants (except `ROLE_CIVILIAN`) can act as a possible value for the <code>role</code> argument.<br>Possible values for <code>Message</code>:<table><tr><th>Value</th><th>Message</th></tr><tr><td>1</td><td>*"You became a Murderer"*</td></tr><tr><td>2</td><td>*"You became a Sheriff"*</td></tr><tr><td>3</td><td>*"You became a Hero"*</td></tr><tr><td>4</td><td>*"You were rewarded the role of Hero"*</td></tr></table> |
| <code>**MM.GetMMSHREMDinterval**(*int* distance)</code> | *int* | Get the interval time in tics between each radar beep depending on the <code>dist</code> distance. Used for Civilians' Sheriff Emerald radar. |
| <code>**MM_IsTimelineCorrect**(*int* timezone1, *int* timezone2)</code> | *boolean* | Check if the events from <code>timezone1</code> can happen in <code>timezone2</code>. For example, if the event has happened in the *Past* the consequence of this event can be seen in the *Present*, *Bad Future*, and *Good Future*. But the event from the *Present*, *Bad Future*, or the *Good Future* cannot be seen in the *Past* (because it happened in the future). For easier understanding imagine a one-way road (timeline): `Past > Present > Bad/Good Future`<br>*Note:* Both of the arguments are `TIMEZONE_*` constants. |
| <code>**MM.GetText**(*string* language, *string* line, [*string*/*int* parameter])</code> | *string* | A safe way to extract the strings from the global MM Text Table (<code>MM.text</code>) without crashing/erroring LUA. When all 3 arguments are given this function returns the value at <code>MM.text[language][line][parameter]</code>. If only <code>language</code> and <code>line</code> arguments are given the function returns the value from <code>MM.text[language][line]</code>. If the text is not found or the arguments are invalid a blank string is returned instead.<br>*Note:* Even if the expected return value is table, this function will return an empty string!<br>*In Debug Builds:* If the text can not be reached or invalid arguments are given an error is triggered with the details. |
| <code>**MM.PunishPlayer**(*player_t* player, *string* message, [*boolean* ban?])</code> | *nil* | Kick player from the game or ban if <code>ban?</code> is set. <code>message</code> is the kick/ban message.<br>*Note:* If the player who is going to be punished is the host, SRB2 automatically closes for this player, causing the server to shut down. |
| <code>**MM_GetWepCfgFlags**(*int* role)</code> | *int* | Returns the Weapon Configuration Flags for the given role. This function usually returns the lower 2 bits of the 4-bit configuration value, however, when the Showdown Duel is active the higher 2 bits are returned. This function always returns `0` for <code>ROLE_CIVILIAN</code> because this role has different weapon configuration values. |

## HUD Library

Functions for HUD rendering code

See the [list of HUD Library functions](https://github.com/LeonardoTheMutant/SRB2-Murder-Mystery/wiki/MM-Graphics-Library#list-of-hud-library-functions)

## Minigames

Functions of global visibility for Pong 2-player Minigame

| Name | Description |
| --- | --- |
| <code>**PONG_SetVelocity**(*int* side) </code> | Set the Pong Ball's velocity. <code>side</code> determines the ball's direction, accepted values are:<table><tr><th><code>side</code> value</th><th>Direction</th></tr> <tr><td><code>< 0</code><td>Left</td></tr> <tr><td><code>0</code></td><td>Random</td></tr><tr><td><code>> 0</code></td><td>Right</td></tr></table> |
| <code>**PONG_Reset**()</code> | Reset the PONG minigame |

## Miscellaneous

| Name | Return value | Description |
| --- | --- | --- |
| <code>**P_GetSectorCeilingZAt**(*sector_t* sector, *int* x, *int* y)</code> | *fixed_t* | Returns the height of the sector ceiling at (x, y), works both for regular sectors and slopes. Ported from SRB2 source code |
| <code>**P_GetFOFTopZAt**(*ffloor_t* fof, *int* x, *int* y)</code> | *fixed_t* | Returns the top height of the FOF at (x, y). Ported from SRB2 source code |
| <code>**P_GetFOFBottomZAt**(*ffloor_t* fof, *int* x, *int* y)</code> | *fixed_t* | Returns the bottom height of the FOF at (x, y). Ported from SRB2 source code |
| <code>**isExtendedASCII**(*string* str)</code> | *boolean* | Returns `true` if the <code>str</code> contains a symbol from Extended ASCII Range (`0x80` - `0xFF`) |
| <code>**isStandartASCII**(*string* str)</code> | *boolean* | Returns `true` if all characters in <code>str</code> are from Standart (Printable) ASCII range (`0x20` - `0x7F`). |
| <code>**valid**(* arg)</code> | *boolean* | Simply checks if both <code>arg</code> and <code>arg.valid</code> are true. |
| <code>**SOC_IsTrue**(* arg)</code> | *boolean* | Returns `true` if the <code>arg</code> says so (<code>"true"</code> as string will return `true`). Useful only for boolean-based SOC arguments. |

# Constants

Here is the list of MM constants:

## Roles

| Constant        | Value | Role     |
| --------------- | ----- | -------- |
| `ROLE_NONE`     | 0     | No role  |
| `ROLE_MURDERER` | 1     | Murderer |
| `ROLE_SHERIFF`  | 2     | Sheriff  |
| `ROLE_CIVILIAN` | 3     | Civilian |
| `ROLE_HERO`     | 4     | Hero     |

## Game messages

Possible messages for <code>MM_ChatprintGlobal()</code>

| `message_id` | Possible value(s) for `var` | Description |
| --- | --- | --- |
| `"MURD_KILLED"`, `"SHERI_KILLED"`, `"HERO_KILLED"` | *string* | "Murderer/Sheriff/Hero by the name of `var` is killed!". For `"SHERI_KILLED"` it just says that the Sheriff is killed |
| `"SHERI_KILLED_DROP"` | *string* | Same as `"SHERI_KILLED"` but also tells that the *Sheriff's Emerald* is dropped |
| `"MURD_DIED"`, `"SHERI_DIED"`, `"HERO_DIED"` | *string* | "Murderer/Sheriff/Hero by the name of `var` has died in an accident (drown, crushed, fell into the pit)!". For `"SHERI_KILLED"` it just says that the Sheriff has died |
| `"SHERI_DIED_DROP"` | *string* | Same as `"SHERI_DIED"` but also tells that the *Sheriff's Emerald* is dropped |
| `"LAST_QUIT"` | One of the [`ROLE_*`](#role-constants-role) constants (except `ROLE_CIVILIAN`) | "The last player with `var` role has left the game!" |
| `"ONE_QUIT"` | One of the [`ROLE_*`](#role-constants-role) constants (except `ROLE_CIVILIAN`) | "One of the players with `var` role has left the game!" |
| `"REPLACE_QUIT"` | One of the [`ROLE_*`](#role-constants-role) constants (except `ROLE_CIVILIAN`) | "Player with the `var` role left the game! Some random Civilian will take his role!" |
| `"INNO_HURT"` | *1* or *2* | "Civilian is hurt" global notice. The context of the message is different depending on who hit the Civilian: 1 - Sheriff, 2 - Hero. |
| `"WIN"` | One of the [`WIN_*`](#win-reasons-win) constants | The end round message. `var` is the reason of the round end. |

## Win reasons

Win reasons for <code>MM_EndRound("WIN")</code> and <code>MM_ChatprintGlobal("WIN")</code> functions

| Constant            | Value | Description                                 |
| ------------------- | ----- | ------------------------------------------- |
| `WIN_MURD`          | 1     | Murderers killed everyone                   |
| `WIN_CIVILS`        | 2     | Sheriffs & Heroes  eliminated all Murderers |
| `WIN_SHERIKILLINNO` | 3     | Sheriff killed the last Civilian            |
| `WIN_HEROKILLINNO`  | 4     | Hero killed the last Civilian               |
| `WIN_NODEFENDERS`   | 5     | All Sheriffs and Heros are dead             |

## Time Zones

Time Zone constants tell in what timezone the player (or an object) is existing right now

| Constant               | Value | Description |
| ---------------------- | ----- | ----------- |
| `TIMEZONE_PAST`        | 1     | Past        |
| `TIMEZONE_PRESENT`     | 2     | Present     |
| `TIMEZONE_FUTURE_BAD`  | 3     | Bad Future  |
| `TIMEZONE_FUTURE_GOOD` | 4     | Good Future |

## Time Warp Sign

These constants describe in which direction in the timeline player will warp

| Constant      | Value | Description       |
| ------------- | ----- | ----------------- |
| `TWS_NONE`    | 0     | Warp is not set   |
| `TWS_PAST`    | 1     | Warping to Past   |
| `TWS_FUTURE`  | 2     | warping to Future |

## Weapon configurations

The constants for the configurations flag checks

| Constant | Value | Description |
| --- | --- | --- |
| `WEPCFG_REDONLY` | 1 | Only the Weapon Slot 1 is usable (Red/Infinite rings. Knife)
| `WEPCFG_DISABLERED` | 2 | Weapon Slot 1 is occupied by the Knife only |