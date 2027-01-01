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
| Level controls | An up arrow, a down arrow and an "Auto" toggle. The arrows move one level at a time, from level 1 up to the highest level reached in the current run. With Auto on, levels advance by themselves. With Auto off, the same level repeats, so a strong enough player can farm its resource. Using an arrow turns Auto off, so the hero stays on the chosen level. |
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

### Orbs (built)

The user decided: the transmutationist makes orbs instead of bars, and each
material has its own orb, such as green gel orbs and green wing orbs.

| Part | How it works |
| --- | --- |
| Orbs | 8 orbs, one for each material. Each takes only its own material. |
| Recipes | Higher materials always need more: green, blue, red and purple gel orbs take 20, 30, 40 and 50 gel, and wing orbs 60, 70, 80 and 90 wings. Gel orbs take 2.5, 5, 10 and 20 minutes, and wing orbs twice as long as gel orbs of the same colour. The times were halved after the first try. |
| Fewer materials | A new upgrade with 8 levels. Each takes 5% off the materials per orb, up to 40%. An orb always needs at least 1. |
| Next orb | Was "Next bar" and "Next colour". Each level unlocks the next orb in the order of the materials: all four gel orbs, then the wing orbs. Monsters added later put their orbs at the end. 7 levels, each paid with orbs of the last orb unlocked. |
| Prices | Each price is one kind of orb, and prices move along the same order as the orbs unlock. Hero upgrades have 8 steps of 10 levels, one for each orb, so 80 levels. Prices that need several kinds of orb may come later ([TODO.md](TODO.md) #19). |
| Saves | Version 10. Bars in older saves become gel orbs of the same colour, and the next colour level becomes the next orb level. |
| Pacing | A simulated player, with 2 hours open and 22 hours closed a day, finishes every transmutationist and hero upgrade on day 18.1. The time to transmute sets the pace, so a player who leaves Auto on finishes at the same time: the hero is defeated on the bat stages and climbs again from stage 1, which brings in every material. |

| Status | Task |
| --- | --- |
| Done | User chooses what wing orbs pay for and their recipe |
| Done | Build orbs, prices with wing orbs and the upgrade for fewer materials |
| Done | Halve the times, unlock orbs in order, and make each price one kind of orb |
| To do | User tries the orbs and their numbers |

### Transmutationist (built)

The user decided: materials are not ores, so turning them into bars is the
transmutationist's work, not the blacksmith's. Everything the blacksmith did
moved to the transmutationist. The blacksmith will use the bars later, in a
design still to come.

| Part | How it works |
| --- | --- |
| What moved | All three tabs: making bars, its upgrades and the hero upgrades. |
| Words | Transmute instead of smelt, and glowing transmutation circles instead of furnaces: "Transmuting speed", "Next bar", "Circles". |
| Look | A cream cat in a purple robe and pointed hat, in a purple stone study with shelves of bottles. While transmuting, the circle on the floor glows, its runes turn and the bar floats in a column of light. Tapping the circle makes it pulse and helps a little. |
| Button | A flask button in the bottom bar, unlocked at Lv 5 with the unlock popup. The Blacksmith button stays, locked, and says the blacksmith comes later. |
| Saves | Version 8. Older saves keep their upgrades, bars and the bar being made. |

| Status | Task |
| --- | --- |
| Done | User chooses what moves, the words, the look and the button |
| Done | Build the transmutationist |
| To do | User tries the transmutationist |
| To do | Design what the blacksmith does with the bars |

### Blacksmith, the first sub-game (approved, built, now the transmutationist)

Now the transmutationist: see "Transmutationist" above. The rest of this
section is kept as it was decided.


Not a separate game, but another way to get stronger. Resources from the battle
are smelted into bars, a new resource. Bars pay for upgrades to the blacksmith
and to the hero, and later for other sub-games.

| Part | How it works |
| --- | --- |
| Screen layout | The top bar of the battle shows gold on the left, the player level in the middle, and a small resources icon button on the right, where the gel is shown now. The button opens a popup with the gels the player has. The bottom bar has the level arrows and Auto, and icon buttons for Upgrades, Blacksmith and More. The battle level is renamed to Stage, for example "Stage 4", so it is not confused with the player level. Locked buttons show a padlock with the player level needed. |
| Opening | A Blacksmith button in the bottom bar opens the blacksmith's view, which fills the screen and has a way back. A More button will hold further sub-games when they come. |
| Unlocking | The blacksmith unlocks at player level 5. See "Player level" below. |
| Screen | A blacksmith cat, who is a townsperson and not the hero, in front of a forge. Three icon buttons switch between the views. Smelting opens first. A small icon button at the top right shows the gels and bars the player has. |
| Smelting view | The player picks a bar, and the furnace smelts one after another by itself while there is gel. It is slow at first: the first green bar takes 60 seconds and 10 green gel. |
| Furnaces | One at first. An upgrade adds more, so several bars can smelt at once. |
| Helping | Tapping the furnace speeds up the current bar, but only a little. |
| Always running | Smelting continues while the player is in the battle, and the battle continues while the player is at the blacksmith. |
| Blacksmith upgrades view | Smelting speed, the next bar type, and the number of furnaces. The first levels cost gel, later levels cost bars. |
| Hero upgrades view | Paid with bars: damage and health in percent, more gold, more gel, finger damage and finger size. |
| Art | Simple placeholder art until the art style is decided ([TODO.md](TODO.md) #13). |

Resources:

| Slime | Drops | Smelts into |
| --- | --- | --- |
| Green | Green gel | Green bar |
| Blue | Blue gel | Blue bar |
| Red | Red gel | Red bar |
| Purple | Purple gel | Purple bar |

For now, 1 bar needs only its own gel. Later bars may need other resources too.
The green bar is available from the start, and the blacksmith upgrade unlocks
the next colour.

### Player level (approved, built)

A global level for the player, separate from the battle levels. Enemies drop
experience, which raises it. It never resets, not even after a defeat. It is
what unlocks the blacksmith, at player level 5.

| Part | How it works |
| --- | --- |
| Experience | Every enemy drops it. Stronger slimes drop more. |
| Levels | The experience needed grows exponentially, about 1.5 times more for each level. A new player reaches level 5 in about 10 to 15 minutes. |
| Rewards | Only unlocks for now, such as the blacksmith at level 5 and later sub-games. |
| Shown | In the top bar, as "Lv 3" with a thin experience bar. |

All numbers go in the balance file, to adjust after playing.

| Status | Task |
| --- | --- |
| Done | Describe the blacksmith |
| Done | Answer questions 26 to 37 |
| Done | Answer questions 38 to 43 |
| Done | User approves the plan |
| Done | Step 1: player level, experience, four gels with the resources popup, Stage naming and icon buttons |
| Done | Step 2: the blacksmith view and smelting with one furnace |
| Done | Step 3: blacksmith upgrades and hero upgrades |
| Open | User tries the pacing of the blacksmith and its upgrades |

### Offline progress (approved, built)

The game keeps earning while it is closed, at half speed and for at most
24 hours. It also catches up when the app comes back from the background.

| Part | How it works |
| --- | --- |
| Time away | The save records the time. On start, the time since then counts, up to 24 hours. Less than 1 minute counts as nothing. If the clock went backwards, nothing is given. |
| How much slower | Half the speed of playing with the app open. 2 hours away count as 1 hour of play. |
| What is earned | The battle is played in the background for that time, with the hero's current upgrades and Auto as the player left it, but no finger and no buying. With Auto on, the hero moves up stages. With Auto off, it repeats the chosen stage, so a player can farm a colour of gel while away. The hero can be defeated, just as when playing. |
| Long absences | To start quickly, at most 1 hour of battle is played in full. For the rest, the gold, gel and experience per second of the last 30 minutes is used. |
| Stage afterwards | With Auto on, the hero starts a new run on the highest stage it cleared while away, with full health. It does not end on a stage it cannot hold. With Auto off, it stays on the chosen stage with Auto off, unless it was defeated there; then it is treated as Auto on. |
| Blacksmith | Smelting continues at half speed, with the gel that was there and the gel earned. |
| Welcome back | A popup shows the time away, the gold, each gel, the bars, the experience and the stages, with a Collect button. |
| Testing | A testing button in debug builds pretends the app was away for 1 hour, to see the popup without waiting. |

All numbers go in the balance file.

| Status | Task |
| --- | --- |
| Done | Describe offline progress |
| Done | Answer questions 45 to 48 |
| Done | User approves the plan |
| Done | Build offline progress |
| Done | User chooses where the hero ends: the highest stage cleared |

### Slower smithing (approved, built)

Smithing should take time, as this is an AFK game, and its upgrades should be
weaker. The aim is that an AFK player finishes every smithing upgrade in about
two weeks.

| Part | Before | Now |
| --- | --- | --- |
| Time per bar | 1, 2, 4 and 8 minutes | 5, 10, 20 and 40 minutes |
| Gel per bar | 10 | 20, 30, 40 and 50 |
| Tapping the furnace | 0.5 seconds off | 0.5% of the bar's time off: 1.5 seconds for green, 12 for purple |
| Next bar colour | 3 green, 5 blue, 8 red bars | 25 green, 40 blue, 60 red bars |
| Extra furnaces | 60 blue gel, 6 blue bars, 6 red bars | 50 blue, 80 red, 120 purple bars |
| Smelting speed | 10 levels of +20% | 20 levels of +5%: 100 to 400 green gel, then 10 to 50 bars of each colour |
| Hero: damage, health | +10% a level | +3% a level |
| Hero: gold, gel | +10% a level | +4% a level |
| Hero: finger damage, size | +5% and +6 a level | +2% and +3 a level |
| Hero: prices | 1 to 2 bars, 1.5 times more a level, next colour every 5 levels, 20 levels | 3 to 4 bars, 1.2 times more a level, next colour every 10 levels, 40 levels |

A simulated AFK player, counted as 2 hours open and 22 hours closed a day:

| Day | What happens |
| --- | --- |
| 0 | The blacksmith unlocks after about 12 minutes of play. The first hero upgrade follows about 10 minutes later. |
| 2.5 | Blue bars |
| 5.6 | The second furnace |
| 7.8 | Purple bars |
| 10 | Smelting speed is at its highest level |
| 11 | The fourth and last furnace |
| 16.6 | Every smithing upgrade is done |

The simulated player goes down to the stage where the slime of the colour it
needs lives. A player who leaves Auto on ends on stage 13, where only purple
slimes live, and then gets no green gel at all. See "Gel by stage".

| Status | Task |
| --- | --- |
| Done | Suggest slower smithing and weaker upgrades |
| Done | User chooses: the suggestions, about two weeks, and stronger tapping |
| Done | Change the numbers and check them with a simulation |
| Open | User tries the new pacing |

### Gel by stage (built)

From [TODO.md](TODO.md) #20. With Auto on, the hero ends on stage 13, where
only purple slimes live, so no green, blue or red gel comes in.

| Part | How it works |
| --- | --- |
| Drops | Every slime drops 1 gel of its own colour, and nothing else. |
| Getting gel | Players go back to earlier stages for the gel of weaker colours. An alchemist who converts resources may come later ([TODO.md](TODO.md) #21). |
| Result | A simulated player who goes down to the stage of the colour it needs finishes every smithing upgrade on day 16.6. A player who never touches the arrows gets stuck early, without green gel. |

| Status | Task |
| --- | --- |
| Done | Try drops of weaker gel from every slime |
| Done | User asks for 1 gel per slime instead of 1, 2, 4 and 8 |
| Done | User asks to remove the weaker gel: players go back to earlier stages |
| Done | With Auto off, the hero stays on the chosen stage while away, so players can farm gel offline |

### Bats (built)

The user chose bats, on new stages after the slimes, and that bars need their
material too.

| Part | How it works |
| --- | --- |
| Stages | Slimes on stages 1 to 13, bats on 14 to 26, mixed the same way: stage 14 is only green bats, stage 26 only purple bats. |
| Stats | Green bats have twice the stats of purple slimes, and each colour doubles: 300, 600, 1200 and 2400 health. Damage, gold and experience are 40, 80, 160 and 320. |
| Drops | 1 wing of their own colour. |
| Bars | Green bars need only green gel. Blue bars also need 5 green wings, red bars 5 blue wings and purple bars 5 red wings. |
| Look | Bats fly above the ground, flap their wings, swoop down to attack and drop when defeated. |
| Saves | Version 7, with the wings. Older saves still load. |

The numbers are a first guess. With Auto on, a hero strong enough for stage 13
moves on to the bats and is defeated there, then starts over from stage 1,
like at any stage it cannot clear.

| Status | Task |
| --- | --- |
| Done | User chooses the monster, where it appears and what its material is for |
| Done | Build bats, wings and bars that need wings |
| To do | User tries the bats and their numbers |
| Done | A cave background for the bat stages, from [TODO.md](TODO.md) #22: light stone, stalactites, rocks and glowing crystals. The slime stages keep the meadow. |

### Materials (built)

The user decided: what monsters drop is called materials, because later
monsters will not be slimes. Each kind of monster drops its own material.

| Part | How it works |
| --- | --- |
| Name | "Materials" for the group. Slimes drop gel: green, blue, red and purple gel. Later monsters drop their own material. |
| Blacksmith | Bars are smelted from a material. Upgrade prices are in materials or bars. |
| Hero upgrade | "More gel" is now "More materials". |
| Saves | Version 6. Older saves still load: their gel becomes the gel material of the same colour. |

| Status | Task |
| --- | --- |
| Done | Rename gel to materials, with gel as the slimes' material |

### Stats popup (built)

The user asked for it: tapping the player level in the top bar opens a popup
with all of the player's stats.

| Group | Stats |
| --- | --- |
| Player | Level, experience towards the next level, total experience |
| Battle | Damage, attack speed, damage per second, health, targets, enemies per wave |
| Finger | Finger damage, its share of the hero's damage, finger size |
| Drops | Gold chance, gold and gel multipliers |
| Blacksmith | Smelting speed, furnaces, colours of bar. Shown once the blacksmith is unlocked. |
| Record | Stage, highest stage this run, slimes defeated |

| Status | Task |
| --- | --- |
| Done | Build the stats popup |
| To do | User tries the stats popup |

### Unlock popups (built)

The user asked for it: when something unlocks, a small popup says so, and Go
takes the player there.

| Part | How it works |
| --- | --- |
| When | On the level up that unlocks it. Only the blacksmith, at Lv 5, unlocks for now. |
| Popup | "Blacksmith unlocked!", its icon and one line about what it does, with Later and Go. |
| Go | Closes the other popups and opens the blacksmith. |
| Later | Closes the popup. The button in the bottom bar is unlocked. |
| While away | The popup shows after Collect in the welcome back popup. |
| Several at once | They show one after the other. |
| Adding more | Each unlock is one line in `model/unlock.dart` and one entry in `unlockInfo`. |

If the app closes while the popup is open, it does not show again. The save
does not record it, so the save format stays the same.

| Status | Task |
| --- | --- |
| Done | Build the unlock popup for the blacksmith |
| To do | User tries the unlock popup |

### Mining and the blacksmith (built)

A sub-game where townsfolk work as miners and dig ores, which the blacksmith
will use. Mostly AFK, with an active part that only ever gives rewards.

| Part | How it works |
| --- | --- |
| Loop | Miners dig ores, even while the app is closed. The blacksmith makes bars from ore and orbs, and the bars pay for miners' tools and hero gear. |
| Bars | Each bar takes ore and an orb, such as copper ore and a green gel orb. Deeper ores need later orbs, so the battle, the transmutationist and mining all feed the blacksmith. |
| Miners | The player starts with one miner. An upgrade adds more, like the circles at the transmutationist. |
| Ores | One ore for each orb, in the same order: copper, tin, iron, silver, cobalt, platinum, titanium and mithril now. There is no gold ore, so it is not confused with the gold coins. Every new kind of monster adds 4 orbs and so 4 ores, so the mine never runs out. The bar of ore N takes orb N. |
| Shafts | Each ore has 5 depths, so 40 depths now. A deeper depth gives more ore but digs slower. Miners are assigned to a depth and dig without stopping, like the circles transmute without stopping. |
| Rich veins | Glowing veins appear on the mine face now and then. Tapping one a few times breaks it for a burst of ore. |
| Events | Now and then something happens in the mine, such as a cave of gems. The player gets a notification wherever they are in the game, and a tap takes them there. Events never punish: missing one only means missing its reward. |
| Kinds of event | Gem cave: tap the gems for a big burst of ore. Lost kitten: find the kitten, who then mines too for a while. Treasure cart: gold or orbs. Friendly mole: twice the digging speed for 10 minutes. |
| Lost kitten | A dark tunnel with a few pairs of glowing eyes. Tap the pair that meows. A wrong pair is a bat that flaps away, and the player tries again. |
| Notification | A small banner slides in at the top of whatever is open: the battle, the transmutationist or a popup. Tapping it opens the mine. No phone notifications. |
| Away | Events that happen while the app is closed wait in the mine, up to a few at a time, until the player comes back and taps them. |
| Mining upgrades | More miners, digging speed, the next depth, and how often rich veins show up. |
| Hero upgrades | A hero tab in the mine, paid with ore, with stats the hero does not have yet: attack speed, critical hits and health regeneration. |
| Bars pay for | Pickaxes for faster digging and lanterns for deeper depths, for the miners, and a weapon and armour for the hero. |
| Testing | Debug builds get a button among the testing tools that starts any event or a rich vein at once, so each can be tried without waiting. Release builds never show it. |
| Opening | The locked Blacksmith button becomes the mine, unlocked at player level 10 with the unlock popup. The blacksmith opens from inside the mine, as a forge by the entrance. |

| Status | Task |
| --- | --- |
| Done | Suggest a design |
| Done | User chooses: miners bought with an upgrade, shafts that always run, events with notifications and no punishment, and rich veins |
| Done | User chooses: bars from ore and orbs, an in-game banner, events that wait while away, and the Blacksmith button at Lv 10 |
| Done | User chooses: one ore per orb with 5 depths each, all four events, finding the kitten by its eyes, mining upgrades, new hero stats paid with ore, and tools and gear from bars |
| Done | Choose the numbers, and check the pacing with a simulation |
| Done | Step 1: the mine, with miners, depths, ores, mine upgrades and the hero tab |
| To do | User tries the mine |
| Done | Step 2: rich veins, events, the banner and the testing button |
| Done | User chooses: bars smelted over time in forges, a lantern for each new ore, one sword and one armour with levels, and pickaxe levels |
| Done | Step 3: the blacksmith, with bars from ore and orbs, tools and gear |
| To do | User tries the blacksmith and its pacing |

Step 1, as built:

| Part | How it works |
| --- | --- |
| Button | The pickaxe button in the bottom bar, where the blacksmith's was. Locked until player level 10, which a new player reaches after about 50 minutes of play. |
| Digging | One haul of the first depth of each ore takes a miner 30 seconds for copper, then 1, 2 min 15 s, 3, 4 min 30 s, 6, 9 and 12 minutes. The five depths of an ore take 1, 1.5, 2, 2.5 and 3 times as long and give 1 to 5 ore. Miners at the same depth share the haul, and moving a miner keeps what was dug. |
| Miners | Each depth has buttons to add a miner, take one away, or move every miner there. A new miner goes to the deepest depth. Miners taken away are idle until sent somewhere. |
| More miners | 10 levels, to 11 miners, from 60 copper up to 5,000 mithril, moving along the ores. |
| Digging speed | 40 levels of +5%, 5 for each ore, from 100 ore, 1.6 times more a level. |
| Next depth | 39 levels, paid with the ore of the deepest depth so far, from 150, 1.8 times more a level. |
| Hero upgrades | Attack speed +2% a level, critical hits 1% chance a level for twice the damage, and regeneration 0.1% of the health a second a level. 80 levels each, 10 for each ore, from 40 to 60 ore, 1.25 times more a level. Critical hits show in red with "!". |
| Saves | Version 11. |
| Pacing | A simulated player, with 2 hours open and 22 hours closed a day, finishes every mine upgrade and mine hero upgrade on day 29, about 11 days after the transmutationist. The bars in step 3 will add to that. The mine does not depend on the battle, so a player who leaves Auto on finishes at the same time. |

Step 2, as built:

| Part | How it works |
| --- | --- |
| Rich veins | Appear only while the mine is on screen, every 3 minutes on average, at one of four places on the wall. They glow, shake and crack as they are tapped, and break after 5 taps for 10 hauls of ore from the deepest depth. Untapped, they fade after 40 seconds. |
| Rich veins upgrade | 8 levels, one for each ore, 300 ore each. Each makes veins 15% of the starting rate more often, down to every 82 seconds. |
| Events | One every 30 minutes on average, while playing or away. Up to 3 wait in the mine, in a strip of buttons under the scene. Each opens a small game in a popup, and closing it before winning keeps the event. |
| Gem cave | Tap 8 gems. Each is worth 3 hauls of the deepest depth, given at the end. |
| Lost kitten | Three pairs of eyes, one of which says "meow" every 2 seconds. Wrong eyes are bats that fly off. The kitten then digs at the deepest depth for 20 minutes, riding the minecart in the scene. |
| Treasure cart | Tap the cart: half the time 20 gold times the player level squared, otherwise 5 orbs of the newest orb. |
| Friendly mole | Tap the mole: the miners dig twice as fast for 10 minutes. It peeks out by the rock face meanwhile. |
| Banner | Slides in below the top bar over whatever is open, except in the mine, and stays 5 seconds. Tapping it closes the popups and opens the mine. Events that happen while away show no banner; the welcome back popup counts them. |
| Testing | An "Ev" button in the top bar of debug builds opens a popup that starts a rich vein or any event at once. |
| Saves | Version 12, with the waiting events and the time left for the kitten and the mole. |
| Pacing | The simulation does not count veins and events. They are a bonus for players who check in, and the kitten and the mole matter most early on. |

Step 3, as built:

| Part | How it works |
| --- | --- |
| Opening | An anvil button in the mine's top bar opens the blacksmith, with the forge, the anvil and a brown blacksmith cat. Tabs: smelting, tools and gear. |
| Smelting | The player picks one bar. Each forge takes its ore and one orb of the same place in the order, then smelts it over time, one bar after another while there is ore and orbs, in the battle, in the mine or away. Tapping the forge takes 0.5% of a bar's time off every bar. Stop gives back the ore and orbs of bars not done, so the ore can pay for the next depth. |
| Bars | Copper 20 ore and 2 minutes, then tin 25 and 3, iron 30 and 4, silver 35 and 5, cobalt 40 and 7, platinum 45 and 9, titanium 50 and 12, mithril 60 and 15. A bar unlocks when the mine reaches its ore. |
| Forge upgrades | Smelting speed: 40 levels of +5%, 5 for each bar, from 3 bars, 1.5 times more a level. Forges: 3 more, for 10 copper, 10 iron and 10 cobalt bars, and 10 titanium bars for a fifth. |
| Pickaxe | 40 levels of +4% digging, from 4 bars, 1.4 times more a level. |
| Lanterns | 7, one for each ore but the last, 8 bars each. The first depth of each ore after copper needs the lantern of the ore before it, and the Next depth row says so. |
| Gear | A sword, +5% damage a level, and armour, +5% health a level. 40 levels each, from 4 bars, 1.4 times more a level. |
| Stats and away | The stats popup has a Blacksmith group. The forges keep going while away, and the welcome back popup shows the bars made. |
| Saves | Version 13, with the smithing levels and the forges. |
| Pacing | The simulated player reaches the first lantern on day 0.8, finishes the hero and transmutationist on day 21, the blacksmith on day 28, and everything on day 31, up from 29. |

## Change log

Newest first.

| Date | Repository | Branch | Change |
| --- | --- | --- | --- |
| 2027-01-01 | `idle_mobile_game` | `main` | The blacksmith, step 3 of the mine: forges smelt bars from ore and orbs, which pay for smelting speed, forges, pickaxes, a lantern for each new ore, a sword and armour; save version 13 |
| 2027-01-01 | `idle_mobile_game` | `main` | The mine, step 2: rich veins and their upgrade, four events with small games, a banner over every screen, and a testing popup for them; save version 12 |
| 2027-01-01 | `idle_mobile_game` | `main` | The mine, step 1: miners dig 8 ores at 40 depths, with mine upgrades and hero upgrades for attack speed, critical hits and regeneration, paid with ore; unlocked at Lv 10 where the blacksmith button was; save version 11 |
| 2027-01-01 | `idle_mobile_dev` | `main` | Plan a mining sub-game: miners, one ore per orb with 5 depths each, rich veins, four events with an in-game banner and a testing button, hero upgrades paid with ore, and bars from ore and orbs at the blacksmith |
| 2027-01-01 | `idle_mobile_game` | `main` | Orbs take half as long and unlock one at a time in the order of the materials, so wing orbs come after purple gel orbs; each price is one kind of orb; hero upgrades have 80 levels; save version 10 |
| 2027-01-01 | `idle_mobile_game` | `main` | The transmutationist makes an orb of each material instead of bars; prices from blue on also take wing orbs; a new upgrade for fewer materials; save version 9 |
| 2027-01-01 | `idle_mobile_game` | `main` | Added the transmutationist, which took over everything the blacksmith did; the blacksmith button is locked until it is designed; save version 8 |
| 2027-01-01 | `idle_mobile_game` | `main` | The bat stages have a cave background |
| 2027-01-01 | `idle_mobile_game` | `main` | Added bats on stages 14 to 26, which drop wings; blue, red and purple bars also need wings; save version 7 |
| 2027-01-01 | `idle_mobile_game` | `main` | Renamed gel to materials: each kind of monster drops its own material, and slimes drop gel; save version 6 |
| 2027-01-01 | `idle_mobile_game` | `main` | Added unlock popups: when the blacksmith unlocks, a popup with Go takes the player there |
| 2027-01-01 | `idle_mobile_game` | `main` | Added a stats popup, opened by tapping the player level |
| 2027-01-01 | `idle_mobile_game` | `main` | With Auto off, the hero stays on the chosen stage while away |
| 2027-01-01 | `idle_mobile_game` | `main` | Removed the weaker gel: slimes drop only gel of their own colour, so players go back to earlier stages for it |
| 2027-01-01 | `idle_mobile_game` | `main` | Every slime drops 1 gel of its own colour, instead of 1, 2, 4 and 8 |
| 2027-01-01 | `idle_mobile_game` | `main` | Every slime also drops 1 gel of each weaker colour, so AFK players on stage 13 get every colour |
| 2027-01-01 | Both | `main` | Work now happens directly in `main`, and Claude commits and pushes without asking first |
| 2027-01-01 | `idle_mobile_game` | `feature/slower-smithing` | Using a stage arrow turns Auto off, so the hero stays on the chosen stage |
| 2027-01-01 | `idle_mobile_game` | `feature/slower-smithing` | Made smithing slower and its upgrades weaker, aiming at about two weeks for an AFK player, and made tapping the furnace take a share of the bar's time |
| 2027-01-01 | `idle_mobile_dev` | `docs/slower-smithing` | Planned slower smithing and weaker upgrades |
| 2027-01-01 | `idle_mobile_game` | `feature/offline-progress` | Added offline progress: the time away plays at half speed for up to 24 hours, also after the app was in the background; the hero ends on the highest stage cleared; smelting continues; a welcome back popup; a "+1h" testing button; save version 5 |
| 2027-01-01 | `idle_mobile_dev` | `docs/offline-plan` | Added offline progress: half speed, up to 24 hours, moving up stages, and smelting at half speed |
| 2027-01-01 | `idle_mobile_game` | `feature/blacksmith-upgrades` | Step 3: added blacksmith upgrades (smelting speed, next bar, furnaces; gel first, then bars) and hero upgrades paid with bars (damage, health, gold, gel, finger damage, finger size), and save version 4 |
| 2027-01-01 | `idle_mobile_game` | `feature/blacksmith` | Step 2: added the blacksmith view with the furnace, anvil and a grey cat, smelting green bars (60 seconds and 10 green gel each, tapping takes off 0.5 seconds), gels and bars in the resources popup, placeholder upgrade views, and save version 3 |
| 2027-01-01 | `idle_mobile_game` | `feature/player-level` | Step 1: added the player level and experience (level 5 after about 11 minutes), four gels in a resources popup, the Stage name, icon buttons with padlocks, save version 2, and a speed button (x1, x5, x20) in debug builds for testing |
| 2027-01-01 | `idle_mobile_dev` | `docs/blacksmith-plan` | Plan approved. The battle level is renamed to Stage |
| 2027-01-01 | `idle_mobile_dev` | `docs/blacksmith-plan` | Recorded answers on the player level, the screen layout and smelting speed. The gels are shown in a popup from a small icon button in the battle top bar |
| 2027-01-01 | `idle_mobile_dev` | `docs/blacksmith-plan` | Recorded answers on the blacksmith, and added a player level with experience |
| 2027-01-01 | `idle_mobile_dev` | `docs/blacksmith-plan` | Added the first draft of the blacksmith sub-game |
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
