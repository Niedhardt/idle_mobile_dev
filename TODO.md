# TODO

Things we want to do later. Move an item to [PLANNING.md](PLANNING.md) when we
start on it.

| # | Task | Details | Added |
| --- | --- | --- | --- |
| 3 | Plan the release | Includes whether to use ads or in-app purchases. | 2027-01-01 |
| 4 | Choose the organisation ID | Reverse-domain form, lowercase letters and digits only, for example `io.github.niedhardt`. Must be final before the first app store upload. Until then the project can use the placeholder `com.example`. | 2027-01-01 |
| 5 | New worlds or chapters | After reaching a new chapter, a defeat takes the player back to the start of that chapter instead of level 1. A new chapter could be what follows the last enemy of the previous one. | 2027-01-01 |
| 6 | Design the sub-games | They are upgraded with the unique enemy resources. They take place in the cat kingdom, and the townspeople there are all cats. The first one, the blacksmith, is being planned in [PLANNING.md](PLANNING.md). | 2027-01-01 |
| 8 | Consider selling a longer offline limit | The limit is 24 hours. An in-app purchase could raise it. Part of the release plan, #3. | 2027-01-01 |
| 9 | Balance the numbers | Mainly how often gold drops. Also offline speed, and enemy health and damage per level. Ongoing once the game is playable. All numbers are in `lib/game/balance.dart`. A simulated AFK player that always buys the cheapest upgrade reaches level 13 in about 40 minutes. | 2027-01-01 |
| 10 | Decide on health drops | A possible chance for enemies to drop health. | 2027-01-01 |
| 12 | Bring back choosing the number of enemies | Removed from the screen for now. Until then it always equals the number of targets, up to the maximum. If it comes back, it belongs in a popup, not on the main screen. | 2027-01-01 |
| 13 | Rethink the art: choose a style and level of detail | The sprites are about 24 pixels wide, too few for the look in the reference image. Options: (a) larger pixel art, about 48 to 64 pixels for the hero and 32 to 48 for enemies, drawn at 1 or 2 game units per pixel instead of 4; (b) smooth, hand-drawn art like the reference, which is not pixel art; (c) a mix, with pixel art for the battle and smooth art for popups and the town. Decide before making more art, because it affects everything after. | 2027-01-01 |
| 14 | Move the art into image files | The art is now rows of letters in `pixel_art.dart`, which only works for small sprites. Bigger or smooth art should be PNG sprite sheets drawn in an editor such as Aseprite (pixel art) or Krita (smooth art), loaded with Flame sprites. The text art can stay as placeholders until then. | 2027-01-01 |
| 15 | Add animation frames | With image files, each character can have separate frames for idle, attack, hit and defeat, played with Flame's sprite animations. Now the code squashes and rotates a single drawing. | 2027-01-01 |
| 16 | Decide who makes the art | Options: draw it ourselves, hire an artist, or buy an asset pack. The game is meant for release, so any bought or commissioned art must allow commercial use. Be careful with AI-generated art, because its use in a commercial game can be unclear. Links to #3, the release plan. | 2027-01-01 |
| 17 | Check the art at real phone sizes | Whatever we choose, test it on a small and a large phone. The game view is 360 x 640 and is scaled to the screen, so art with too few pixels looks blocky on large screens. | 2027-01-01 |
| 18 | More blacksmith upgrades | The first version has smelting speed, the next bar type and the number of furnaces. Ideas for later: less gel per bar, a chance of an extra bar, and faster smelting while the app is closed. | 2027-01-01 |
| 19 | Bars that need several materials | Blue, red and purple bars now need wings too. More kinds of monster may add more. | 2027-01-01 |
| 21 | An alchemist | A sub-game where players convert materials, such as one colour of gel into another, if they want to. Until then, players go back to earlier stages for the gel of weaker colours. | 2027-01-01 |
| 22 | A look for each kind of stage | The bat stages use the same meadow as the slimes. They could have their own background, such as a cave at dusk. | 2027-01-01 |

## Maybe

Ideas we have not decided to do.

| # | Idea | Details | Added |
| --- | --- | --- | --- |
| 7 | Prestige within a chapter | Makes the chapter the player is in more difficult and more rewarding. Could be an upgrade. Not in the first version. | 2027-01-01 |
