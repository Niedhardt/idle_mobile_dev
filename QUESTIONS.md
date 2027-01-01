# Questions

Claude's questions for the user. Write answers in the "Answer" column; Claude
then moves the row to "Answered".

## Open

| # | Topic | Question | Details | Answer |
| --- | --- | --- | --- | --- |
| 8 | Setup | Which organisation ID should the app use? | Flutter needs one in reverse-domain form, such as `com.example`, to create the project. It becomes part of the app ID, which cannot be changed after release on the app stores. | Later, see [TODO.md](TODO.md) #4 |
| 9 | Setup | Do you have access to a Mac? | iOS apps can only be built on macOS, so without a Mac we would need a cloud build service. Android and web work from Windows. | |

## Answered

| # | Topic | Question | Answer | Date |
| --- | --- | --- | --- | --- |
| 1 | Repository | How should `main` get its first commit? | The user created it on GitHub from the setup branches | 2027-01-01 |
| 2 | Repository | Should `idle_mobile_dev` be on GitHub too? | Yes: `git@github.com:Niedhardt/idle_mobile_dev.git` | 2027-01-01 |
| 3 | Game | Which engine or framework should we use? | Flutter with Flame | 2027-01-01 |
| 4 | Game | Which platforms come first? | Android, iOS and web (web mainly for testing) | 2027-01-01 |
| 5 | Game | Which parts of Idle Obelisk Miner do you want to keep, and what should be different? | The endless progression. Details are in [PLANNING.md](PLANNING.md) | 2027-01-01 |
| 6 | Game | What should the first playable version contain? | See "First playable version" in [PLANNING.md](PLANNING.md) | 2027-01-01 |
| 7 | Game | Is this a hobby project or meant for release? | Meant for release. Details later, see [TODO.md](TODO.md) #3 | 2027-01-01 |
| 10 | Progression | On defeat, how far back do the enemies go, and what does the player keep? | Back to level 1. The player keeps all currency and upgrades. New worlds may change this later, see [TODO.md](TODO.md) #5 | 2027-01-01 |
| 11 | Progression | What do enemies drop, and what can it be spent on? | Gold, rarely, for fundamental upgrades. A unique enemy resource, always, for sub-games. Upgrades increase both. | 2027-01-01 |
| 12 | Progression | Is there a permanent reset bonus (prestige) on top of this? | Not in the first version. Players may stay on a level to farm, and may want to restart. | 2027-01-01 |
| 13 | Progression | Does the game progress while the app is closed? | Yes, slower and for at most 24 hours. In-app purchases could perhaps raise the limit. | 2027-01-01 |
| 14 | Combat | How do enemies hurt the character? | The character strikes first when enemies spawn. After that, enemies attack automatically at a fixed speed. | 2027-01-01 |
| 15 | Combat | How many enemies does the character attack at a time? | One at first, more with upgrades. Holding is now question 18. | 2027-01-01 |
| 16 | Combat | Does health come back during a run? | Perhaps through a chance for enemies to drop health, see [TODO.md](TODO.md) #10 | 2027-01-01 |
| 17 | Combat | How should the wave percentages round when they do not divide evenly? | To the nearest whole enemy | 2027-01-01 |
| 18 | Combat | What exactly does holding on an enemy do? | The finger is an extra damage source with an area around it, so it can hit several enemies. The automatic attacks continue and cannot be controlled. | 2027-01-01 |
| 19 | Progression | How does a player stay on a level? | With an Auto toggle: when it is off, the same level repeats. Up and down arrows move one level at a time when possible. | 2027-01-01 |
| 20 | Progression | Is every enemy level a new kind of enemy with its own resource? | No. Each mix of two enemies is its own level, so a new enemy is fully introduced every four levels. The game starts with slimes, where each colour has its own difficulty. | 2027-01-01 |
| 21 | Progression | How far up can the up arrow go? | The highest level reached in the current run | 2027-01-01 |
| 22 | Progression | What happens to Auto after a defeat? | It turns on | 2027-01-01 |
| 23 | Progression | Does each slime colour drop its own resource? | For now, all slimes drop the same resource and stronger colours drop more. To be revisited, see [TODO.md](TODO.md) #11 | 2027-01-01 |
| 24 | Progression | What comes after the last enemy we have drawn? | Not decided. Probably a new chapter, see [TODO.md](TODO.md) #5. Prestige within a chapter is a maybe, #7. | 2027-01-01 |
| 25 | Progression | How many enemies does a new player start with? | 1 | 2027-01-01 |
| 26 | Blacksmith | Where is the button that opens the blacksmith? | A Blacksmith button in the bottom bar, and a More button for further sub-games later. | 2027-01-01 |
| 27 | Blacksmith | Is the blacksmith there from the start, or unlocked later? | At level 5, but of a new global player level. Enemies drop experience. See questions 38 to 40. | 2027-01-01 |
| 28 | Blacksmith | Which bars are there? | Each slime colour drops its own gel, and each gel makes its own bar. One to one for now; later bars may need other resources ([TODO.md](TODO.md) #19). | 2027-01-01 |
| 29 | Blacksmith | How does smelting work? | Select a bar and it smelts one after another. Slow at first. | 2027-01-01 |
| 30 | Blacksmith | How many furnaces are there? | One furnace, and an upgrade for more. | 2027-01-01 |
| 31 | Blacksmith | Does smelting continue while the player is in the battle? | Yes. | 2027-01-01 |
| 32 | Blacksmith | Can the player tap to help, as in the battle? | Yes, but the effect is minimal. | 2027-01-01 |
| 33 | Blacksmith | What do the blacksmith upgrades improve? | Smelting speed, the next bar type, and the number of furnaces for now. More ideas in [TODO.md](TODO.md) #18. | 2027-01-01 |
| 34 | Blacksmith | What do the hero upgrades improve? | Yes: damage and health in percent, more gold, more gel, finger damage and finger size. | 2027-01-01 |
| 35 | Blacksmith | Which view opens first, and what are the three views called? | Icons instead of names. | 2027-01-01 |
| 36 | Blacksmith | Is the blacksmith cat the hero, or a townsperson? | A townsperson. | 2027-01-01 |
| 37 | Blacksmith | What about the art? | Simple placeholder art for now. | 2027-01-01 |
| 38 | Player level | What does the player level give, besides unlocking things? | Only unlocks for now. | 2027-01-01 |
| 39 | Player level | How much experience do enemies give, and how fast do levels come? | Stronger slimes give more. The experience needed grows exponentially, about 1.5 times more per level. Level 5 after about 10 to 15 minutes. | 2027-01-01 |
| 40 | Player level | Where is the player level shown? | In the top bar, as "Lv 3" with a thin experience bar. | 2027-01-01 |
| 41 | Screen | The bottom bar is getting full. Should its buttons become icons too? | Yes, icons for Upgrades, Blacksmith and More, with a padlock and level on locked ones. | 2027-01-01 |
| 42 | Screen | With four gels and four bars, where are they shown? | Gels and bars are shown in the blacksmith view, behind a small icon button at the top right. The battle's top bar shows gold, the player level, and a small icon button where the gel is shown now, which opens a popup with the gels. | 2027-01-01 |
| 43 | Blacksmith | How slow is "slow at first"? | The first green bar takes 60 seconds and 10 green gel, for now. | 2027-01-01 |
| 44 | Screen | The battle level and the player level both show as "Lv". Rename the battle level? | Yes, to Stage, for example "Stage 4". | 2027-01-01 |
| 45 | Offline | How much slower than playing should offline be? | Half speed. | 2027-01-01 |
| 46 | Offline | Should offline time move the hero up stages? | Yes, let the hero move up stages. | 2027-01-01 |
| 47 | Offline | Should smelting continue while the app is closed? | Yes, also at half speed. | 2027-01-01 |
| 48 | Offline | What should the welcome back popup show? | As suggested: the time away, the gold, each gel and the experience, and a Collect button. | 2027-01-01 |
