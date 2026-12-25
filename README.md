# DDNet local bot patch

This repository carries a patch for DDNet 20.3. It adds a local dummy pilot
that can follow and help the main tee, a bot-debug overlay, configurable
decision depth/population/reaction delay, and optional automatic dummy
connection. A separate `Advanced AI` settings tab enables an independent
planner, priority-based targeting, predictive hook trials, teamwork policy,
short target/stuck memory, and bounded simulation. It is opt-in; disabling it
keeps the legacy `CBotBrain` path.

The patch adds support for zero to three local dummy connections. DDNet 20.3
is extended from one built-in dummy slot to three separate net clients:
`CONN_DUMMY`, `CONN_DUMMY_2`, and `CONN_DUMMY_3`. The menu exposes the desired
count, add/remove buttons, and automatic connection. Extra connections
now use their own snapshots, target memory, movement planner, and debug
status. Bots avoid claiming targets already selected by a lower-numbered bot
so a group can spread out to help teammates or block opponents.
Automatic connection keeps the main tee selected so its controls remain with
the player.

Apply `ddnet-local-bot-20.3.patch` to the DDNet 20.3 source tree.
