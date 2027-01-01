# Planning

What we are working on now, and a log of all changes.

## Current work

### Project rules and setup

| Status | Task |
| --- | --- |
| Done | Create `idle_mobile_dev` with the rules and planning documents |
| Done | Add `CLAUDE.md` and `README.md` to `idle_mobile_game` |
| Done | Connect `idle_mobile_dev` to GitHub |
| Open | User reviews the rules |
| Done | Choose the engine and platforms |
| Done | Create `main` in both repositories (user) |
| Done | Merge the setup pull requests into `main` (user) |
| Done | Create the Flutter and Flame project in `idle_mobile_game` |
| Open | Answer the open questions in [QUESTIONS.md](QUESTIONS.md) |

### Endless progression (approved 2027-01-01)

The main focus is AFK play: the game plays itself, and the player can help.

| Part | How it works |
| --- | --- |
| Enemies | A group of enemies spawns on the screen. A new player starts with 1 enemy. The number is as many as the character can attack at once, up to a maximum that an upgrade raises. Letting the player choose is left out for now. |
| Waves | When every enemy on the screen is dead, a new wave spawns. |
| Attacking | The character attacks automatically, one enemy at a time at first. An upgrade lets it attack more at once. The player does not control which enemies it attacks. |
| Turn order | The character always strikes first when a wave spawns. After that, enemies attack automatically at a fixed speed. |
| Finger damage | Holding a finger on the screen damages every enemy in an area around it. This is separate from the automatic attacks, which continue as normal. |
| Health | The character has a limited amount of health. Enemies may get a chance to drop health (not decided). |
| Difficulty | The levels gradually replace one enemy with the next, stronger one in a fixed pattern. |
| Defeat | When health runs out, the enemies go back to level 1. The player keeps all currency and upgrades, and Auto turns on. |
| Screen layout | Gold and gel at the top. A compact bar at the bottom with the level arrows, Auto and an Upgrades button. Menus open as popups over the battle, which keeps running. |
| Level controls | An up arrow, a down arrow and an "Auto" toggle. The arrows move one level at a time, from level 1 up to the highest level reached in the current run. With Auto on, levels advance by themselves. With Auto off, the same level repeats, so a strong enough player can farm its resource. |
| Offline | The game progresses while closed, at a slower speed and for at most 24 hours. |

Drops:

| Drop | How often | Used for | Upgrade |
| --- | --- | --- | --- |
| Gold | Rarely | Fundamental upgrades | More gold |
| Enemy resource, one per kind of enemy | Always | Upgrading sub-games (planned later) | More resources |

Each mix of enemies is its own level. It takes four levels to go from one enemy
to the next, stronger one. The game starts with slimes in several colours, where
each colour is its own enemy with its own difficulty. Example with four colours,
which are still to be decided:

| Level | Enemies |
| --- | --- |
| 1 | 100% green |
| 2 | 75% green, 25% blue |
| 3 | 50% green, 50% blue |
| 4 | 25% green, 75% blue |
| 5 | 100% blue |
| 6 | 75% blue, 25% red |
| 7 | 50% blue, 50% red |
| 8 | 25% blue, 75% red |
| 9 | 100% red |
| 10 | 75% red, 25% purple |
| 11 | 50% red, 50% purple |
| 12 | 25% red, 75% purple |
| 13 | 100% purple |

A level is one wave. With Auto on, clearing it moves on to the next level. With
Auto off, the same mix spawns again.

When the split is uneven, the number of stronger enemies is rounded to the
nearest whole enemy, with exact halves rounded up.

Art style: cute, simple pixel art. Colour variants reuse the same drawing.

Art direction, from a reference image the user shared: round "mochi" cats
where head and body are one soft blob, small ears, faces low on the head with
dot or closed eyes, blush and a tiny mouth. Warm dark-brown outlines and ink,
and soft pastel colours.

Theme: a cat kingdom. The hero is a round, chonky yellow-orange tabby cat with
a sword. It blinks and breathes. The townspeople are cats too, and arrive with the sub-games.

For now, all slimes drop the same resource, and stronger colours drop more of it.
Each new kind of enemy brings its own resource.

What comes after the last enemy is not decided. The current idea is a new
chapter.

Not in the first version: prestige, sub-games and new chapters. See
[TODO.md](TODO.md).

| Status | Task |
| --- | --- |
| Done | Describe the main loop |
| Done | Answer questions 10 to 17 |
| Done | Answer questions 18 to 20 |
| Done | Answer questions 21 to 24 |
| Done | User approves the plan |

### First playable version (approved 2027-01-01)

The aim is to find out whether the main loop is fun.

| Include | Leave for later |
| --- | --- |
| One character and 4 slime colours, which gives 13 levels | Bats, wolves and other enemies |
| Waves, automatic attacks, finger damage and defeat | New chapters and prestige |
| Level arrows and the Auto toggle | Sub-games |
| Gold, plus slime resource that is only collected | Spending the slime resource |
| Upgrades for damage, attack speed, health, number of targets and maximum enemies | Upgrades for gold, resources and finger damage |
| Saving the game | Offline progress |
| Simple placeholder art | Final pixel art |

After level 13, the game repeats that level.

| Status | Task |
| --- | --- |
| Done | Decide what the first version contains |
| Done | Step 1: character, slimes, automatic attacks, the 13 levels and defeat |
| Done | Step 2: finger damage, level arrows and the Auto toggle |
| Done | Step 3: gold, slime resource and the five upgrades |
| Done | Step 4: saving the game |
| Done | User plays the first version and gives feedback |
| Done | Move upgrades to a popup, make the level controls compact, and remove choosing the number of enemies |

## Change log

Newest first.

| Date | Repository | Branch | Change |
| --- | --- | --- | --- |
| 2027-01-01 | `idle_mobile_game` | `feature/compact-ui` | Redrew the hero as a round mochi cat that blinks and breathes, and changed the ink and greys to warm browns |
| 2027-01-01 | `idle_mobile_game` | `feature/compact-ui` | Replaced the hero with a chonky cat, for the cat kingdom theme |
| 2027-01-01 | `idle_mobile_game` | `feature/compact-ui` | Moved upgrades to a popup, made the level controls a compact bottom bar, and removed choosing the number of enemies |
| 2027-01-01 | `idle_mobile_game` | `feature/combat-loop` | Added finger damage, level arrows, Auto, choosing the number of enemies, gold and gel drops, five upgrades and saving |
| 2027-01-01 | `idle_mobile_game` | `feature/combat-loop` | Added the character, slimes, automatic attacks, 13 levels and defeat |
| 2027-01-01 | `idle_mobile_dev` | `docs/progression-plan` | Approved the main loop and the contents of the first playable version |
| 2027-01-01 | `idle_mobile_dev` | `docs/progression-plan` | Corrected the plan so that each mix of enemies is its own level |
| 2027-01-01 | `idle_mobile_dev` | `docs/progression-plan` | Added arrow limits, Auto after defeat and resource rules to the plan, and a Maybe list to `TODO.md` |
| 2027-01-01 | `idle_mobile_dev` | `docs/progression-plan` | Corrected levels to two enemies each, added slime colours and the pixel art style |
| 2027-01-01 | `idle_mobile_dev` | `docs/progression-plan` | Added the level arrows and Auto toggle to the progression plan |
| 2027-01-01 | `idle_mobile_dev` | `docs/progression-plan` | Added finger damage and choosing the number of enemies to the progression plan |
| 2027-01-01 | `idle_mobile_dev` | `docs/progression-plan` | Added drops, combat, farming and offline rules to the progression plan |
| 2027-01-01 | `idle_mobile_dev` | `docs/progression-plan` | Added the first draft of the endless progression |
| 2027-01-01 | Both | `main` | User created `main`, made it the default branch and merged the setup pull requests |
| 2027-01-01 | `idle_mobile_game` | `feature/flutter-setup` | Set up the Flutter and Flame project with a placeholder screen |
| 2027-01-01 | `idle_mobile_dev` | `docs/project-rules` | Added choosing the organisation ID to `TODO.md` |
| 2027-01-01 | `idle_mobile_game` | `docs/project-setup` | Added the engine and platforms to `CLAUDE.md` and `README.md` |
| 2027-01-01 | `idle_mobile_dev` | `docs/project-rules` | Recorded answers on engine, platforms, progression and release |
| 2027-01-01 | `idle_mobile_game` | `docs/project-setup` | Added `.gitignore` for IDE files |
| 2027-01-01 | `idle_mobile_dev` | `docs/project-rules` | Added `.gitignore` for IDE files |
| 2027-01-01 | `idle_mobile_dev` | `docs/project-rules` | Changed questions, TODOs and tasks to tables |
| 2027-01-01 | `idle_mobile_dev` | `docs/project-rules` | Connected the repository to GitHub |
| 2027-01-01 | `idle_mobile_game` | `docs/project-setup` | Added `CLAUDE.md` and `README.md` |
| 2027-01-01 | `idle_mobile_dev` | `docs/project-rules` | Created the repository with rules and planning documents |
