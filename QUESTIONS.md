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
