- Uploads PASS Time specific data to logs.tf for display by [more.tf](https://more.tf) using in-game commands
- Fixes "uber bug" where medics who use Ubercharge are not able to pick up the ball without respawning
- Simple PASS Time specific anticheat
- Prints chat messages for the following PASS Time events:
    - Scoring (with assists)
    - Saving/blocking
    - Intercepting
    - Stealing
    - Panaceas
    - Win strats
    - Handoffs
    - Etc
- Also prints to STV with tick count for major game events for ease of fragmovie creation
- Prints end of round statistics in chat (optional) and in console

### Commands

> [!IMPORTANT]
> Value shown is the default value.

```
CHAT COMMANDS
/more, .more - Open most recent log in more.tf in-game.
/pass, .pass, /p4ss, .p4ss - Open up the client settings menu.
```
```
CLIENT CONVARS/CONCOMMANDS
NAME                     DEFAULT  DESCRIPTION
sm_pt_menu               cmd      Open menu to change plugin-specific client settings (shown below).
sm_pt_suicide            cmd      Commit suicide; good for a type of bomb called a deathbomb.
sm_pt_countdowncaption   0        If 1, print chat messages for JACK spawn timer.
sm_pt_jackpickup_hud     0        If 1, show HUD message when you pick up the JACK.
sm_pt_jackpickup_chat    0        If 1, show chat message when you pick up the JACK.
sm_pt_jackpickup_sound   0        If 1, play sound when you pick up the JACK.
sm_pt_togglechatprint    1        If 1, print end of round chat summaries.
sm_pt_simplechatprint    0        If 1 alongside sm_pt_togglechatprint, simplify end of round chat summaries.
```
```
SERVER CONVARS
NAME                                     DEFAULT  DESCRIPTION
sm_pt_stock_blocklist                    0        If 1, disable ability to equip shotgun, stickies, and needles; this is needed as allowlists can't normally block stock weapons.
sm_pt_block_instant_respawn              0        If 1, disable class switch ability while dead to instantly respawn.
sm_pt_disable_intercept_blur             1        If 1, disable blurry screen overlay after intercepting or stealing.
sm_pt_disable_jack_drop_item_collision   1        If 1, disables the jack colliding with dropped ammo packs or weapons.
sm_pt_print_events                       0        If 1, enables printing of passtime events to chat both during and after games. Does not affect logging.
sm_pt_print_events_fun                   0        If 1 along sm_pt_print_events, enables printing of additional "fun" stats to chat. Does not affect logging.
sm_pt_practice                           0        If 1, enables practice mode; when the round timer reaches 5 minutes, add 5 minutes to the timer.
sm_pt_logs_verbose                       0        If 1, prints additional logs to server console useful for plugin debugging and not much else.
sm_pt_winstrat_kills                     0        If 1, kills players that grab the ball too fast after it spawns from the upper spawner.
sm_pt_medic_can_splash                   1        If 1, Crusader's Crossbow arrows may damage (neutralize) the ball.
sm_pt_medic_splash_pushes_ball           1        If 1 alongside sm_pt_medic_can_splash, Crusader's Crossbow arrow damage to the ball will knockback the ball.
sm_pt_goal_heal                          0        How much standing near the goal should heal players per tick - there are two ticks per second. 0 is off.
sm_pt_allow_instant_resupply             0        If 1, allows clients to use sm_pt_resupply.
sm_pt_instant_resupply_time_between      0.5      How much time to not allow successive uses of sm_pt_resupply.
```
```
ADMIN COMMANDS
NAME            FLAGS (PERMISSIONS)  DESCRIPTION
sm_ptsnapshot   ADMFLAG_GENERIC      Replies with a snapshot of plugin values
sm_ptspawnball  ADMFLAG_CONFIG       Spawn the ball forcefully, by starting the game and tournament restarting once the ball is spawned.
```