# Arena bots: ten days of teaching neural networks to play a team shooter

An original team arena shooter, built from scratch, and the bots that learned to play it. Two small teams fight short rounds with rifles: at first only to eliminate each other, later with attackers planting a device at one of two sites and defenders defusing it, each player carrying a smoke and a flash. The bots are neural networks that see only what a player could see (enemies only while in view, sounds within earshot, teammates as on a minimap), aim under human-like limits on turn speed and reaction time, and learn by self-play: millions of rounds against copies of themselves, mostly on one Windows PC with a graphics card, with short tests on a Mac and in the cloud.

Strength is measured on a **fixed ladder**: every bot plays thousands of rounds against the same five reference bots and gets one rating (100 points more means winning about 64% of rounds against the other). Each test had its pass mark written down before it started.

**In short:** from 327 on the first day to about 1585 ten days later, with the biggest gains in the first week. Since 11 December the best bot has stayed level, and the open problems are a bot that varies its play without losing strength, and one that uses what it saw earlier in the match.

## Videos

Click a picture to play the clip. "From above" clips show the whole map; "first person" clips show one bot's own view, with its key presses at the bottom left.

| | |
|---|---|
| [![](videos/01-gunfights-2v2.jpg)](videos/01-gunfights-2v2.mp4)<br>**1. Gunfights, two a side** (4 to 5 Dec). A round between two copies of the bot after a night of self-play, on the first map. [First-person view](videos/01-gunfights-2v2-first-person.mp4) | [![](videos/02-first-plants-and-defuses.jpg)](videos/02-first-plants-and-defuses.mp4)<br>**2. The first plants and defuses** (5 Dec). Bots that had never planted were taught with a warm-up of near-instant plant and defuse times. Here a plant, then a defuse. |
| [![](videos/03-two-sites.jpg)](videos/03-two-sites.mp4)<br>**3. Two places to plant** (6 Dec). Maps with two sites, so the attackers choose where to strike; a plant and a defuse. | [![](videos/04-three-a-side.jpg)](videos/04-three-a-side.mp4)<br>**4. Three a side** (6 to 7 Dec). The two-a-side bot widened to see a third teammate and enemy, then trained on: five kills, a plant and a defuse. |
| [![](videos/05-smoke-and-flash.jpg)](videos/05-smoke-and-flash.mp4)<br>**5. Smoke and flash** (7 Dec). The first bots to use their flash well: 17 blinds in one round. [First-person view](videos/05-smoke-and-flash-first-person.mp4) (the view washes white while the player is blind) | [![](videos/06-written-weights-new-best.jpg)](videos/06-written-weights-new-best.mp4)<br>**6. Designed weights, then trained** (8 to 9 Dec). A new best bot that started from network weights written by hand, playing the previous best. |
| [![](videos/07-new-champion-vs-previous.jpg)](videos/07-new-champion-vs-previous.mp4)<br>**7. New champion against the previous one** (10 Dec). Attack, plant, and the last defender caught looking away. | [![](videos/08-champion-new-look.jpg)](videos/08-champion-new-look.mp4)<br>**8. The champion in the game's new look** (11 Dec). Defending a planted site against three attackers. [First-person view](videos/08-champion-new-look-first-person.mp4) |
| [![](videos/09-trained-against-exploiters.jpg)](videos/09-trained-against-exploiters.mp4)<br>**9. Trained against exploiters** (11 Dec). A night of training against bots built to beat it. A slow attack: the plant at 26 seconds, the last defender found 17 seconds later. | [![](videos/10-varied-bot.jpg)](videos/10-varied-bot.mp4)<br>**10. The varied bot** (12 Dec). Taught team "play calls" so it does not play the same round every time; here against itself. |

## Timeline

### Building the game
*3 to 4 Dec*

Before any training, an original arena shooter was built from scratch: a fast simulator of team gunfight rounds with one rifle, armor, sound, and human-like limits on how fast and precisely a bot can aim. It runs thousands of games at once, gives identical results on the Mac and the Windows PC, and a browser viewer lets a person watch, replay or play a match.

### Learning to win gunfights
*4 to 5 Dec*

Rounds were won only by eliminating the other team. The bot beat the hand-written bots within 22 minutes, then trained by self-play and kept getting stronger for about three hours before levelling off and drifting toward waiting out the clock. New movement rules made shooting on the move inaccurate; a fresh pair of runs on those rules levelled off after about four hours. Ladder rating: 327 for the first bot, about 560 after self-play.

### Learning to plant and defuse
*5 Dec*

Attackers now had to plant a device at a site and defenders defuse it, on three new maps. Runs that went straight to self-play never planted: the reward for walking toward the site did not reach the attackers, and the 3-second hold on the plant key was never discovered. The cure was a warm-up that starts with near-instant plant and defuse times and lengthens them step by step; with it, a long run learned both. Rating: about 840.

### Does a reward for planting help?
*5 to 6 Dec*

A small permanent reward for planting was tested the controlled way: runs from the same saved bot, identical except for the reward, judged by rounds won against each other. It met its mark once and not on repeat, and a heavy planting reward made bots plant less. Making bots plant more gave more plants, not more wins.

### Maps made even, then two sites
*6 Dec*

Measurements showed defenders reaching one site 6.5 seconds before any attacker, so each map was redrawn for equal arrival times. Then came maps with two sites, so attackers can choose where to strike. Rating: about 1,020.

### Three a side
*6 Dec*

Team size became a setting. A two-a-side bot was widened to see the extra players and kept everything it knew; trained on, it became far stronger than its start, planted often and was close to even between attack and defence. Rating: about 1,315.

### Smoke and flash
*6 Dec*

Each player got one smoke and one flash a round. In the first five tests the bots threw both away at the first moment of every round, or stopped using them. Rewards for blinding an enemy and for flash assists, a flash that stays up 2 seconds and a short spark fixed it: the flash was learned in six tests out of six, blinding about 0.9 enemies a throw. Rating: about 1,400.

### A fixed ladder to measure strength
*6 Dec, evening*

Runs with identical settings differed widely head to head, so a fixed ladder of saved bots became the yardstick: every new bot is rated against all of them, one rating per bot, good to about 20 to 40 points. Its first finding: the three-a-side run had stopped getting stronger after about an hour.

### Smoother turning, a smoke worth having, and a panel of five
*7 Dec*

Overnight the owner asked for three things by morning: the smoke and flash used properly, defenders that defuse, and a view that does not shake. On one measure people reverse their view direction about 0.25 times a second and the bots 2.95; a small cost on each reversal brought one run down to 0.23 to 0.45, but that run lost strength. Paying defenders to walk to the device and adding practice rounds after a plant did not raise how often they defused. A measurement showed a smoke is worth having yet unused: a defender's smoke on the planted device plus a scripted walk-in defuse won 73.5% of planted rounds against 49.8% without it, while bots given easy smoke spots stopped smoking within half an hour. Head-to-head results also turned out circular (one bot beat a second, which beat a third, which beat the first), so from then on candidates were judged against a fixed panel of five strong bots, and all 35 bots from earlier eras were re-rated in the full game on one scale.

### Aiming for 1600
*8 Dec*

The owner set 1600 as the day's target; the best bot stood at 1484. Cloud runs tried network weights written directly (designed, not learned): kept frozen they hurt, left trainable they were not shown to help, though they taught defenders to smoke the planted device (52.7% of planted rounds, against none before) and to defuse about twice as often. Successive promotions each beat the previous best head to head while the rating against the panel stayed near 1480, and a round-robin of 13 bots put the five best within 21 points of each other. A literature review called this a known failure, choosing opponents badly and crowning on head-to-head, and recommended a standing "hall" of past bots weighted toward those the learner loses to; the first runs with it did not beat the old best. A duel study found the bots' handicap close to human (they see an enemy 0.19 s late, the fast end of human reaction), and that night the owner set a hard rule: every input must be something a player could know, which ruled out two existing inputs.

### New inputs and a pull toward the champion
*9 Dec*

Two player-side inputs were added: the nearest corners that could hide an enemy, and where each enemy was last seen. With a few written units that hold the aim at head height toward the nearest corner, a PC run improved for four hours and was crowned at about 1528, 56 points above the previous champion. Runs still peaked and then slid, so a pull toward the champion was built (a penalty for straying from its play): without it a run sat about 4 points lower against the panel, and at half strength it produced the next champion, at about 1544. An overnight test of a memory of the last three rounds failed: blanking the memory changed nothing.

### More inputs, a bigger network, the same level
*10 Dec*

Distances to walls in twelve directions and an estimate of how far each enemy could have walked came next; runs with them ended level with the champion, and on mirrored maps the wall input gave nothing. A network twice as wide, trained six hours in the cloud, beat the champion 54.7% head to head and was crowned, but on the fixed ladder it rated 1544.2, exactly level. The owner said the game was not squeezed dry, since he could still beat the bots: they did the same thing every round and missed footsteps. A measurement agreed: the champion attacked site A in 72 to 98% of rounds depending on the map, and the first kill came at one of two fixed spots at a median of 4 to 5 seconds.

### The owner plays the champion
*10 to 11 Dec*

That night the owner played the champion and won 20 rounds to 5, with 39 kills and 6 deaths. In 72% of his kills the bot did not have him in view when first hit, and 28% came on bots facing away from his audible approach: the bots never checked side angles or turned to sound, because no self-play opponent ever stood away from the main fight. To measure the weakness, exploiters (specialist bots) were trained for one hour against a frozen champion; one trained to attack site B won 72.1% of its attack rounds against the champion's defence, where the champion wins 46.5% against itself. A night of retraining with exploiters among the opponents held about 62% against the champion, yet each fresh exploiter still won 59 to 72% against it. Weakening the pull let the learner move away from the champion's habits: one hour gave 67.4% against it and a rating of 1583, the highest of the project (the champion measured the same way: 1556).

### Same round every time
*11 to 12 Dec*

The owner refused to play again until a bot stopped repeating its round. Training against opponents with other set-ups lifted the strong line to 72.0% against the champion, yet it still planted at the same site 95 to 97% of the time on two of three maps, and a fresh one-hour attacker beat it 67.6%. Play calls (a site or defence set-up drawn for the team each round) were then taught by imitation, pulling the learner toward a specialist whenever its call came up; after 30 minutes this gave the first bot that played a different round, but its score against the champion fell from 66.4% to 59.1%, and a bonus for following calls let them fade to chance within half an hour. By the next morning the best varied bots beat the champion 65 to 69% head to head, partly a match-up edge, yet rated only 1478 to 1502 on the fixed ladder, 55 to 80 points below it. A separate leader network that chose the calls learned to exploit its one training opponent rather than to vary.

### The PC goes silent; an opponent that adapts
*12 to 13 Dec*

At 13:30 on 12 Dec the Windows PC that did most of the training stopped answering and was not reached again; the Mac is about seven times slower for full training, so only the small leader network was trained there. The next morning the owner summed up two days as "the result is -100" and asked why strength and variety should trade off at all. The diagnosis: no opponent, in training or testing, ever adapted within a match, so remembering earlier rounds never paid. A cloud run against opponents that switch set-up based on the learner's last three rounds produced the first varied bot to keep near the champion's strength (1546 against about 1556), and it beat that adapting opponent 64.0% where the champion managed 41.6%. But its use of memory, visible after one hour, had faded by the end, one map stayed one-sided (site A 91% of the time), and a fresh one-hour attacker still beat it 59.3%.

### Sides that swap every round
*13 to 14 Dec*

Late on 13 Dec the owner asked whether the trouble was that teams swap attack and defence every round. A check confirmed the swap: the memory held the last three rounds, so at most two were on the current side and the same opposing side was never seen twice in a row, which fits every test in which blanking the memory changed nothing. A "halves" rule was built (sides swap after rounds 6, 12 and 18) and a cloud run trained under it for 2.3 hours, but it still made no use of its memory and fell from 1549 to 1531.

### One last cloud run
*14 Dec*

With the remaining cloud budget, one run was made from the strongest bot, under the halves rule, with exploiters and set-up bots as opponents and nothing changed midway. Its mark was fixed before it started: 1600 on the fixed ladder, judged once. After 1.3 hours it finished at 1582 against its start's 1585: level, with its memory still unused.

### Where it stands (14 Dec)

The strongest bot measured is still the one from 11 Dec at about 1583 to 1585, some 27 points above the crowned champion measured the same way, and well short of the 1600 hoped for on 8 Dec, the 1700 target set on 13 Dec and the owner's own estimated level near 1900. A review of the whole record found that ladder gains came only from closing a skill or information gap (new inputs and aim units, defusing rewards, the pull), never from changing the opponent mix alone; head-to-head wins of 53 to 56% over a previous champion averaged 7 points lower on the ladder. Variety can be had, through taught play calls or an adapting opponent, but has cost about 10 to 80 points of strength, and a fresh one-hour attacker still won about 53 to 68% against every bot it was tried on. No bot uses its memory of earlier rounds, even with sides kept for six rounds, and nothing in the record shows the bots learned to turn to sound or check side angles. The PC that did most of the training has been unreachable since 12 Dec, and the cloud budget is nearly spent.

| Date | Best bot on the fixed ladder | Note |
|---|---|---|
| 7 Dec | 1404 | A smoke-and-flash run; it became one of the five reference bots |
| 8 Dec | 1484 | Written weights left trainable; the day's target was 1600 |
| 9 Dec | about 1544 | Half-strength pull, crowned; the new inputs gave 1528 that morning |
| 10 Dec | 1549.5 | Bigger network at 2 hours, not crowned; its crowned final rated 1544.2 |
| 11 Dec | 1583 | Weaker pull after 1 hour; the champion measured the same way: 1556 |
| 12 Dec | 1505 | Only varied bots measured; the best was about 50 under the champion |
| 13 Dec | 1546 | Trained against an adapting opponent |
| 14 Dec | 1585 | The 11 Dec bot re-measured under the halves rule; the last run ended at 1582 |

Ratings in the earlier chapters are on the same scale: every rating here is measured against the five reference bots, fixed at 1317.5, 1404.2, 1328.6, 1315.8 and 1379.2.


---

The game, maps, bots and clips are original to this project. Clips are rendered frame by frame from saved match replays.
