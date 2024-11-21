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
- Every command and its effect below

### Commands

> [!IMPORTANT]
> First value before forward slash is default.

```
CHAT
/more, .more - Open most recent log in more.tf in-game.
/pass, .pass, /p4ss, .p4ss - Open up the client settings menu.

CLIENT
sm_pt_menu               cmd    # Open menu to change plugin-specific client settings (shown below).
sm_pt_suicide            cmd    # Commit suicide; good for a type of bomb called a deathbomb.
sm_pt_countdowncaption   0/1    # If 1, print chat messages for JACK spawn timer.
sm_pt_jackpickup_hud     0/1    # If 1, show HUD message when you pick up the JACK.
sm_pt_jackpickup_chat    0/1    # If 1, show chat message when you pick up the JACK.
sm_pt_jackpickup_sound   0/1    # If 1, play sound when you pick up the JACK.
sm_pt_simplechatprint    0/1    # If 1, simplify end of round chat summaries.
sm_pt_togglechatprint    1/0    # Toggle printing of end of round chat summaries.

SERVER
sm_pt_stock_blocklist                       0/1    # If 1, disable ability to equip shotgun, stickies, and needles; this is needed as allowlists can't normally block stock weapons.
sm_pt_block_instant_respawn                 0/1    # If 1, disable class switch ability while dead to instantly respawn.
sm_pt_disable_intercept_blur                1/0    # If 1, disable blurry screen overlay after intercepting or stealing.
sm_pt_disable_jack_drop_item_collision      1/0    # If 1, disables the jack colliding with dropped ammo packs or weapons.
sm_pt_print_events                          0/1    # If 1, enables printing of passtime events to chat both during and after games. Does not affect logging.
sm_pt_practice                              0/1    # If 1, enables practice mode. When the round timer reaches 5 minutes, add 5 minutes to the timer.
```