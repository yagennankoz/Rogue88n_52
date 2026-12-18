# Rogue88n_52 Manual

日本語: [MANUAL.md](MANUAL.md)

This is the player's manual for the port of Rogue 5.2 to the NEC PC-8801. All screens and messages in the game are in English; this manual quotes them as they appear.

About the original: Rogue 5.2 is a version of Rogue written in 1982 by Michael Toy, Ken Arnold, Glenn Wichman and others for Berkeley (4.1BSD). This port is based on the reconstructed source by RogueForge (https://github.com/rogueforge/rogue5.2 , tag `19820720-bsd4.1`), which is proven to match byte for byte the real 4.1BSD binary on the CSRG Archive CD. The differences from the original and the known limitations are collected in the last section, "Differences from the original / known limitations".

## Introduction

You are an adventurer entering the Dungeons of Doom. Your goal is to find **the Amulet of Yendor**, deep underground, and bring it back to the surface.

- Each level of the dungeon is generated automatically. Go down the stairs (`%`) to go deeper. While you do not have it, one Amulet is placed on each level **from level 26 down**.
- With the Amulet in hand you can **go up** the stairs (`<`). Going up from level 1 takes you to the surface and wins the game.
- When your HP reaches 0 you die and the game is over. Saving is only "save and quit"; there is no going back after death (see "Saving and restoring").
- At startup you are asked `Who are you? `. Pressing RETURN without typing starts the game with the stored default name (initially "rogue"). A name you type is used for that game only and does not change the default. To change the default name itself, edit Name on the options screen (`o`). The name is engraved on the tombstone and in the Top Ten. When you resume a restored game, you are not asked for a name.

You start with HP 12/12, Str 16 and experience level 1. Your pack holds a +1/+1 mace in hand (letter `a`), a +1/+0 bow (`b`), 25 to 39 arrows (`c`), ring mail being worn (armor class 6, `d`) and one food (`e`).

## Starting the game

- Put the game disk (Rogue88n_52.d88) in drive 1 and boot. Booting takes a while (about 20 seconds). During loading, `Rogue 5.2 PC-88 -- loading...` is shown at the top of the screen (for the first few seconds before the main program starts loading, the screen from before the boot may remain). After you enter your name, `Hello <name>, welcome to the dungeon of doom...` stays on screen until the first level has been generated and keys are accepted. When the next level is generated, for example after going down the stairs or falling through a trap door, `just a moment while I dig the dungeon...` is shown until generation ends and keys are accepted. Keys are not accepted yet while these messages are shown. Graphics VRAM is used as a cache during play, which removes most of the disk waits when picking up or using items, when a trap goes off, when teleporting and so on (only the first time in each situation you may wait a little while the cache is loaded).
- If there is saved data, you are asked `Restore your last game? ` at startup (see "Saving and restoring"). If you do not restore, you are then asked for your name.
- When the game ends (death or quitting), pressing a key after the score display reboots the machine so you can play again from the start. After saving, the machine does not reboot: it shows `Saved. Reset or switch off - the game resumes on the next boot.` and stops. Reset or switch off; the game resumes from the save on the next boot (see "Saving and restoring").

## The screen

The screen is 80×25 characters: the top line is the message line, the map is below it and the bottom line (line 24) is the status line. The display is monochrome text (some things are shown in reverse video, for example while monster detection is in effect). Diagonal bolts and the slashes of the tombstone are drawn with a slash glyph, not the ¥ sign.

### Map symbols

| Symbol | Meaning |
|---|---|
| `@` | You |
| `A`–`Z` | A monster (the letter tells the kind; see the table under "Monsters") |
| `.` | Room floor |
| `-` / `\|` | Room wall |
| `#` | Passage |
| `+` | Door |
| `%` | Stairs |
| `^` | A trap you have found |
| `*` | A pile of gold |
| `:` | Food |
| `,` | The Amulet of Yendor |
| `?` | Scroll |
| `!` | Potion |
| `/` | Wand or staff |
| `)` | Weapon |
| `]` | Armor |
| `=` | Ring |

- Inside a room you see the whole room, except in a dark (unlit) room, where you see only the squares around you. In passages you also see only your surroundings. Terrain you have seen stays on screen for the rest of the level, but when you leave a room its floor is no longer shown (walls, doors and objects remain).
- Monsters and items are shown only while they are in view (for exceptions such as invisible monsters, see each entry).
- The `/` command tells you what any symbol means (type the character you want to look up).

### The status line

Example: `Level: 1  Gold: 0  Hp: 12(12)  Str: 16(16)  Ac: 6  Exp: 1/0`

| Field | Meaning |
|---|---|
| `Level:` | The dungeon level (depth) you are on. Not your experience level |
| `Gold:` | Gold carried. It is the basis of your final score |
| `Hp:` | Current HP (maximum HP in parentheses) |
| `Str:` | Strength, with the maximum in parentheses. The current value shown includes ring bonuses |
| `Ac:` | Armor class: the value of the armor you wear. **Lower is better**; with no armor it is 10 |
| `Exp:` | Experience level / experience points |
| Word at the end | Hunger state. It gets worse in the order `Hungry` → `Weak` → `Faint` (see "Hunger and eating") |

### The message line and --More--

- Events are reported in English on the top line of the screen.
- When a new message comes before you have read the previous one, `--More--` is shown and the game waits for a key, so that you do not miss important messages. For a short moment after it appears (about 0.4 seconds) only SPACE continues; after that any key does. Holding a key down does not continue: you must release it and press again. This rule prevents skipping messages by mashing keys. Running stops while `--More--` is waiting (counted repeats do not stop).
- Notes you can answer again on the spot, such as a mistyped answer to a prompt (asking for an item letter, a direction and so on), are shown directly without `--More--`, and the next input is accepted while they stay on screen. A prompt that has been answered is cleared from the line.
- `Ctrl-R` or `Ctrl-P` shows the last message again. `Ctrl-L` redraws the screen.
- The key you press to continue past `--More--` does not count as input for the next prompt (such as choosing an item). Holding it down does not enter it twice.

### Reading the inventory

- `i` shows the inventory. Each line has the form "lowercase letter `)` description"; the letter is the item's letter. Type this letter to name an item in a command.
- The list is grouped by kind. Within a kind, items appear in the kind's own order (for weapons: mace, long sword, bow, arrows, dagger…), and a new kind is added at the end. Each item keeps its letter: when you pick it up it gets the first free letter, which does not change while you hold it (picking up something new does not shift the letters of other items). Letters are assigned again after saving and restoring, so they may change then.
- How descriptions read:
  - Weapons: when identified, "to-hit bonus, damage bonus name", as in `+1, +1 mace`. Unidentified, the bonuses are hidden.
  - Armor: when identified, as in `+1 ring mail [armor class 6]`, with the difference from plain armor of that kind at the front and the armor class at the end.
  - Wands and staffs: when identified, the charges left are added at the end, as in `[4 charges]`.
  - Items in use are marked `(being wielded)` (weapon), `(being worn)` (armor), or `(on left hand)` / `(on right hand)` (ring).
- `I` shows a single item you name. `D` lists the potions, scrolls, rings and wands/staffs you have identified or named so far (one kind after another).
- You can carry up to 22 items (see "Pack limit"). If you try to pick up something when the pack is full, `you can't carry anything else` is shown and the object stays on the floor.

## Commands

During play, `?` shows the list of commands.

### Moving and fighting

- `h` (left), `j` (down), `k` (up), `l` (right) and the diagonals `y u b n` move you in eight directions. The numeric keypad (1–9) works too (keypad `5` rests; `0` has no direction and counts as a digit). The cursor keys (↑↓←→) also move you up, down, left and right. Shift + cursor key is a plain run and Ctrl + cursor key a careful run; they also work with a count prefix, with `f` and at direction prompts. When a command is expected, BS and TAB also move you left (when typing text, such as your name, BS still erases a character).
- Moving toward a monster attacks it with your weapon.
- Diagonal moves are restricted: they are possible only if both squares beside the move are passable. You cannot cut the corner of a wall diagonally.
- You pick objects up automatically by stepping on them.
- On the stairs, `>` goes down and `<` goes up. Without the Amulet, magic stops you from going up. Away from stairs these keys do nothing.

### Running

A direction key together with a modifier key keeps you moving in that direction until something stops you. Both kinds of run stop when you press any key other than the running direction (that key only stops the run and is not taken as a command; normal input resumes with the next key). Pressing the running direction again does not stop the run. A run advances one step per frame (about 1/60 second), and thrown objects and bolts from wands take two frames per square on screen. This pacing keeps the path visible; it does not change the game itself.

- **Shift + direction (or an uppercase key) = plain run**: runs until you bump into a wall, attack a monster, are attacked by one and so on. With the passgo option on, you follow turnings in passages automatically.
- **Ctrl + direction = careful run**: a way of running added by this port. Besides the stops of a plain run, it also stops when a monster, an item, stairs or a found trap comes near, when a door is next to you (up, down, left or right), and at a fork in a passage. These extra stops do not work while you are blind.
- **`f` + direction = run until you find something**: the original's way of running; it stops under almost the same conditions as the careful run.

### Count prefix

Press digit keys on the main keyboard (not the keypad) before a command to repeat it that many times. This is mostly for searching (`s`) and resting (`.`) (for example, `10s` searches ten times). `ESC` cancels it. During the repeat, pressing any key other than the repeated command stops it at once (same rule as running: that key is not taken as a command).

### Command list

| Key | Action |
|---|---|
| `h j k l` / `y u b n` | Move (also keypad 1–9 and cursor keys; attacks a monster) |
| Shift / uppercase + move | Plain run (also Shift + cursor key) |
| Ctrl + move | Careful run (added by this port; also Ctrl + cursor key) |
| `f` + direction | Run until you find something |
| `.` / keypad `5` | Rest (spend one turn in place) |
| `0-9` + command | Count prefix (searching, resting, etc.) |
| `>` / `<` | Go down / up stairs (the Amulet is required to go up) |
| `i` / `I` | Inventory list / single-item display |
| `D` | List of identified items |
| `d` | Drop |
| `t` + direction | Throw (give the direction, then the item) |
| `z` + direction | Zap a wand or staff (give the direction, then the wand) |
| `q` | Quaff a potion |
| `r` | Read a scroll |
| `e` | Eat food |
| `w` / `W` / `T` | Wield a weapon / wear armor / take off armor |
| `P` / `R` | Put on / remove a ring (you are asked which hand) |
| `c` | Name an item (call) |
| `s` | Search (for hidden doors, passages and traps) |
| `^` + direction | Identify a trap (the name of a found trap in that direction) |
| `/` | Look up what a symbol means |
| `o` | Options screen |
| `Ctrl-R`, `Ctrl-P` | Repeat the last message |
| `Ctrl-L` | Redraw the screen |
| `?` | Help (command list) |
| `S` | Save and quit |
| `Q` | Quit (you are asked `really quit?`; `y` quits) |
| `!` | Shell escape (does nothing in this port; see "Differences from the original") |
| ESC | Cancel a command |

- An unsupported key shows `Illegal command`.

### Answering prompts

- When you choose an item you are asked something like `which object do you want to quaff? (* for list): `. You can type the letter directly, or press `*` to show the inventory and press a letter key on the list to choose that item right away (`-- letter: use it, ESC: cancel --` is shown at the bottom of the screen). The list shows only the kinds that matter for the action (dropping and identifying show everything). If the list does not fit on one screen, SPACE or another key goes to the next page; on the last page, a key that is not a letter returns to the prompt. `*` goes back to the first page. `ESC` cancels.
- Prompts in 5.2 do not filter by kind. For example, the `q` prompt appears even if you have no potion, and choosing something of another kind is refused with `Yuk! Why would you want to drink that?`. For scrolls it is `There is nothing on it to read`, and for rings `It would be difficult to wrap that around a finger`.
- A letter with no item shows `'x' is not a valid item` and you choose again.
- At a direction prompt, give the direction with the movement keys, the keypad or the cursor keys. `.` (or keypad `5`) means "here".
- When typing a name or a call name, BS erases a character. BS with Shift or Ctrl held down also erases.

## Items

You pick up an item automatically by stepping on it. Scrolls, potions, food and missiles of the same kind are merged into one stack. Items appear in these proportions: potions 27%, scrolls 30%, food 17%, weapons 8%, armor 8%, rings 5%, wands and staffs 5%.

### Identifying and naming

- Potions, scrolls, wands/staffs and rings are unknown at first. Potions are shown by color (as in `a blue potion`), scrolls by title (a string of magic-sounding syllables, as in `a scroll titled 'foo barf rech'`), wands and staffs by material (the name of a wood or metal and wand or staff, as in `a steel wand`) and rings by stone (`a diamond ring`).
- **Which appearance goes with which kind is random in every game.** Using a potion or scroll identifies every item of that appearance from then on. Wands and rings are not identified by use; identify them with a scroll of identify.
- With `c` (call) you can give your own name (a guess) to an item not yet identified. It is shown as in `a potion called xxx` and also appears in the `D` list. With the askme option on, you are asked for a name automatically when you use an unidentified item.
- Weapons and armor reveal their bonuses when you wield or wear them.
- A cursed item cannot be removed once equipped (`You can't. It seems to be cursed.`). A scroll of remove curse lifts the curse. You also cannot throw a cursed item you have equipped.

### Weapons (10 kinds)

Damage is given as "wielded / thrown". Of the two bonuses on an identified weapon (as in `+1, +1 mace`), the first is the to-hit bonus and the second the damage bonus.

| Weapon | Damage (wielded / thrown) | Notes |
|---|---|---|
| mace | 2d4 / 1d3 | +1, +1 in your starting kit |
| long sword | 3d4 / 1d2 | |
| short bow | 1d1 / 1d1 | For shooting arrows. +1, +0 in your starting kit |
| arrow | 1d1 / 2d3 | Effective when shot with a bow. Found in groups of 8–15 |
| dagger | 1d6 / 1d4 | For throwing |
| two handed sword | 4d4 / 1d2 | |
| dart | 1d1 / 1d3 | For throwing. Groups of 8–15 |
| crossbow | 1d1 / 1d1 | For shooting bolts |
| crossbow bolt | 1d2 / 2d5 | Effective when shot with a crossbow. Groups of 8–15 |
| spear | 2d3 / 1d6 | For throwing |

- About 10% of weapons found on the floor are cursed (to-hit −1 to −3) and about 5% are blessed (to-hit +1 to +3).
- Arrows and bolts thrown (shot) while wielding the matching bow or crossbow hit much more often and do more damage.

### Armor (8 kinds)

Armor class (`Ac` on the status line) is **better when lower**. Armor is identified automatically when worn.

| Armor | Armor class | Frequency |
|---|---|---|
| leather armor | 8 | 20% |
| ring mail | 7 | 15% |
| studded leather armor | 7 | 15% |
| scale mail | 6 | 13% |
| chain mail | 5 | 12% |
| splint mail | 4 | 10% |
| banded mail | 4 | 10% |
| plate mail | 3 | 5% |

- About 20% of armor found on the floor is cursed (armor class +1 to +3, i.e. worse) and about 8% is blessed (−1 to −3, i.e. better). The ring mail you start with is one better than usual, at class 6.
- **Only leather armor does not rust.** Other armor gets a worse armor class from the attacks of the rust-beetle and other causes of rust (see "Monsters"). There is no scroll of protect armor, but a ring of maintain armor prevents rust.

### Potions (14 kinds)

Quaff with `q`. Quaffing identifies the kind.

| Potion | Frequency | Effect and message |
|---|---|---|
| of confusion | 8% | Confused for about 20–40 turns. `wait, what's going on here. Huh? What? Who?` |
| of paralysis | 10% | You cannot move for a few turns. `you can't move` |
| of poison | 8% | Str drops by 1–3 (no effect with a ring of sustain strength). `you feel very sick now` (when prevented, `you feel momentarily sick`) |
| of gain strength | 15% | Str rises by 1, and so does the maximum. `you feel stronger, now. What bulging muscles!` |
| of see invisible | 2% | For about 850 turns you see invisible monsters. `this potion tastes like slime-mold juice` (with your fruit's name) |
| of healing | 15% | Restores "experience level × d4" HP. If this goes over the maximum, the maximum HP rises by 1. `you begin to feel better` |
| of monster detection | 6% | For about 20 turns, all monsters on the level are shown in reverse video (if there are none: `you have a strange feeling for a moment, then it passes`) |
| of magic detection | 6% | Shows where the magic items on the level are |
| of raise level | 2% | Your experience level rises by 1. `you suddenly feel much more skillful` |
| of extra healing | 5% | Restores "experience level × d8" HP. Going well over the maximum raises the maximum HP by 1–2. `you begin to feel much better` |
| of haste self | 4% | For 4–7 turns, monsters move only every other turn. `you feel yourself moving much faster` (quaffing another while it lasts makes you faint) |
| of restore strength | 14% | Str returns to its maximum. `hey, this tastes great. It make you feel warm all over` |
| of blindness | 4% | You are blind for a long time (about 850 turns). `a cloak of darkness falls around you` |
| of thirst quenching | 1% | No effect. `this potion tastes extremely dull` |

- After monster detection wears off, sleeping monsters may stay on screen in reverse video. They disappear when the monster moves, when you enter its room or when you change levels (this is how the original 5.2 behaves).

### Scrolls (15 kinds)

Read with `r`. Reading identifies the kind.

| Scroll | Frequency | Effect and message |
|---|---|---|
| of monster confusion | 8% | Your hands glow, and the next monster you hit is confused. `your hands begin to glow red` |
| of magic mapping | 5% | Shows all walls, passages, doors, stairs and traps on the level (hidden doors and passages are revealed too) |
| of hold monster | 3% | Monsters within two squares cannot move |
| of sleep | 5% | You fall asleep for a few turns while only the monsters move |
| of enchant armor | 8% | The armor you wear gets 1 better armor class, and its curse is lifted |
| of identify | 27% | Identifies one item you then choose, of any kind |
| of scare monster | 4% | Reading it only makes you hear laughter. Its real use is to drop it: monsters will not step onto the square where it lies. If you pick it up again after dropping it, it crumbles to dust |
| of gold detection | 4% | Shows where the piles of gold on the level are |
| of teleportation | 7% | Teleports you to a random place on the level |
| of enchant weapon | 10% | Either the to-hit or the damage bonus of the weapon in hand is raised by 1, and its curse is lifted |
| of create monster | 5% | A monster appears on a square next to you |
| of remove curse | 8% | Lifts the curse from everything in your pack. `you feel as if somebody is watching over you` |
| of aggravate monsters | 4% | Wakes every monster on the level. Also reveals mocklings |
| of blank paper | 1% | Nothing is written on it. `this scroll seems to be blank` |
| of genocide | 1% | The kind of monster whose letter you give will not appear any more. `you have been granted the boon of genocide` |

### Rings (14 kinds)

Put on with `P`, remove with `R`. One on each hand, two in all. Rings with a number show it once identified, as in `[+1]`. Such rings are normally +1 or +2, and −1 when cursed. Some rings make you hungry faster while worn (slow digestion does the opposite).

| Ring | Frequency | Effect |
|---|---|---|
| of protection | 9% | Armor class better by its number |
| of add strength | 9% | Str higher by its number |
| of sustain strength | 5% | Str is not lowered by poison and the like |
| of searching | 10% | Searches around you automatically every turn |
| of see invisible | 10% | You see invisible monsters |
| of adornment | 1% | No effect |
| of aggravate monster | 10% | Cursed. Monsters are drawn to you more easily |
| of dexterity | 8% | To-hit higher by its number |
| of increase damage | 8% | Damage higher by its number |
| of regeneration | 4% | Restores 1 HP every turn |
| of slow digestion | 9% | You get hungry more slowly |
| of teleportation | 5% | Cursed. Teleports you at random from time to time |
| of stealth | 7% | You are less likely to wake sleeping monsters |
| of maintain armor | 5% | Your armor does not rust |

- When putting a ring on you are asked which hand. You cannot put one on if both hands are taken.
- A cursed ring cannot be removed (`You can't. It seems to be cursed.`).

### Wands and staffs (14 kinds)

Zap with `z`, giving a direction. The effect reaches the first monster in a straight line. Bolts (lightning, fire, cold) reach up to six squares and bounce off walls. Charges are limited; once identified, the charges left are shown as `[N charges]` (initially 10–19 for light, 3–7 for the others). Zapping an empty one does nothing. Zapping does not identify the kind (judge it from what happens when it hits, or use a scroll of identify). You can also wield one as a weapon: a wand does 1d1 damage and a staff 2d3.

| Wand / staff | Frequency | Effect |
|---|---|---|
| of light | 12% | Lights up the room you are in. In a passage: `the corridor glows and then fades` |
| of striking | 9% | Hits an adjacent monster with the wand. Hits easily (to-hit +100); damage 1d8+3, rarely 3d8+9 |
| of lightning | 3% | A lightning bolt. 6d6 damage when it hits |
| of fire | 3% | A fire bolt. 6d6 damage. Dragons reflect it and are unharmed |
| of cold | 3% | A cold bolt. 6d6 damage |
| of polymorph | 15% | The monster hit turns into another kind (its HP becomes that of the new kind) |
| of magic missile | 10% | Fires a missile that always hits. Damage 1d4+1 |
| of haste monster | 9% | The monster hit becomes twice as fast |
| of slow monster | 11% | The monster hit moves at half speed |
| of drain life | 9% | You lose half your HP, which is dealt as damage in equal shares to all monsters in the room (around you, in a passage) |
| of nothing | 1% | Nothing happens |
| of teleport away | 5% | Sends the monster hit somewhere else on the level |
| of teleport to | 5% | Pulls the monster hit next to you |
| of cancellation | 5% | Cancels the special abilities of the monster hit: rusting, stealing, draining and so on no longer work, and invisibility and a mockling's disguise are removed |

### Food, gold and the Amulet

- **Food**: there are rations (`ration of food`) and slime-molds (`slime-mold`, a fruit). Eating restores much of the hunger clock (see "Hunger and eating"). About 30% of rations taste bad (`yuk, this food tastes awful`, worth 1 experience point); a good one gives `yum, that tasted good`, and the fruit always gives `my, that was a yummy slime-mold` (the fruit's name can be changed in the options).
- **Gold**: you pick up a pile of gold (`*`) automatically by stepping on it. Deeper levels have larger amounts, and it all counts toward your final score.
- **The Amulet**: the Amulet of Yendor, shown as `,`. While you do not have it, one is placed on each level from 26 down. Holding it lets you go up the stairs; going up from level 1 wins the game. While you hold it, normal hunger stops.

### Throwing

`t` throws; give the direction, then the item.

- A thrown object has its effect or does damage if it hits a monster. One that misses lands on the floor, or vanishes if there is no room to land.
- You can throw equipped items (they are taken off automatically), but not cursed ones.
- You can also throw a potion at a monster, but the effect depends on the kind.

### Pack limit

- You can carry up to 22 items. A stack of the same thing counts as one.
- You cannot drop something (`d`) where an object already lies. Dropping an item you have several of drops only one.

## Monsters

The letter tells the kind of monster (alphabetical, from `A` giant ant to `Z` zombie).

### How they work

- Which kinds appear depends on the depth. Deeper levels have mainly stronger kinds, and below level 26 every kind appears strengthened (higher level and experience value).
- Many monsters are asleep at first. Hostile kinds wake up when you come near and chase you; the others do not attack until you attack them or the like.
- An awake monster usually comes at you by the shortest way. Bats and incorpreapers wander about erratically.
- When a monster hits you, `The bat hits.` is shown; when it misses, `The bat misses.`. When you attack it is `You hit the bat.` / `You miss the bat.`, and when you kill it, `You have defeated the bat.`.
- Some monsters carry an item, with a chance that depends on the kind, and drop it when killed (the leprechaun steals gold instead; see "Monsters with special abilities").
- As time passes, new wandering monsters may appear on the level. The longer you stay on one level, the more dangerous it gets (evil eyes, leprechauns, nymphs, incorpreapers, mocklings and dragons do not appear as wanderers).
- A monster's HP is "level × d8" (the sum of as many eight-sided dice as its level).

### List

"Armor" is the armor class: **lower is tougher** (the same direction as your `Ac`). "Levels" is a guide to the dungeon levels where the kind is most likely to appear.

| Letter | Name | Levels | Level | Armor | Damage | Exp | Carries |
|---|---|---|---|---|---|---|---|
| A | giant ant | 3–12 | 2 | 3 | 1d6 | 9 | 0% |
| B | bat | 1–8 | 1 | 3 | 1d2 | 1 | 0% |
| C | centaur | 8–17 | 4 | 4 | 1d6/1d6 | 15 | 15% |
| D | dragon | 22– | 10 | −1 | 1d8/1d8/3d10 | 6800 | 100% |
| E | evil eye | 2–11 | 1 | 9 | none | 5 | 0% |
| F | flytrap | 15–24 | 8 | 3 | grows | 80 | 0% |
| G | gnome | 6–15 | 1 | 5 | 1d6 | 7 | 10% |
| H | hobgoblin | 1–10 | 1 | 5 | 1d8 | 3 | 0% |
| I | incorpreaper | 16–25 | 8 | 3 | 4d4 | 120 | 0% |
| J | jackal | 1–7 | 1 | 7 | 1d2 | 2 | 0% |
| K | kobold | 1–6 | 1 | 7 | 1d4 | 1 | 0% |
| L | leprechaun | 7–16 | 3 | 8 | 1d1 | 10 | gold |
| M | mockling | 19– | 7 | 7 | 3d4 | 100 | 30% |
| N | nymph | 11–20 | 3 | 9 | none | 37 | 100% |
| O | orc | 4–13 | 1 | 6 | 1d8 | 5 | 15% |
| P | primewyrm | 21– | 15 | 6 | 2d12/2d4 | 4000 | 70% |
| Q | quillimp | 10–19 | 3 | 2 | 1d2/1d2/1d4 | 32 | 30% |
| R | rust-beetle | 9–18 | 5 | 2 | none | 20 | 0% |
| S | snake | 1–9 | 1 | 5 | 1d3 | 2 | 0% |
| T | troll | 13–22 | 6 | 4 | 1d8/1d8/2d6 | 120 | 50% |
| U | ur-vile | 18– | 8 | 2 | 3d4/3d4/2d5 | 200 | 40% |
| V | vampire | 20– | 8 | 1 | 1d10 | 350 | 20% |
| W | wraith | 14–23 | 5 | 4 | 1d6 | 55 | 0% |
| X | xenophage | 17–26 | 7 | −2 | 1d3/1d3/1d3/4d6 | 190 | 0% |
| Y | yeti | 12–21 | 4 | 6 | 1d6/1d6 | 50 | 30% |
| Z | zombie | 5–14 | 2 | 8 | 1d8 | 6 | 0% |

### Monsters with special abilities

- **giant ant**: its bite may poison you and lower your Str by 1 (`you feel a sting in your arm and now feel weaker`). A ring of sustain strength prevents this.
- **bat**: always flutters about in random directions, so it is hard to pin down.
- **dragon**: breathes fire. When it is in a straight line with you (vertical, horizontal or diagonal), flames come at you from time to time (`The flame hits you.` / `The flame misses you.`).
- **evil eye**: does no damage, but when its attack hits, its gaze holds you and you cannot move for 2–3 turns (`you are transfixed by the gaze of the evil eye`). Meanwhile only the monsters move.
- **flytrap**: does not move, but when its attack hits from next to you, it holds you and you cannot move away. While you are held, each hit does more damage than the last. Killing it frees you. It cannot hold you while you levitate.
- **incorpreaper**: invisible. A potion or ring of see invisible lets you see it. It moves erratically like a bat.
- **leprechaun**: when its attack hits, it steals some of your gold and vanishes (`your purse feels lighter`). The amount depends on the depth, and with bad luck you lose even more.
- **mockling**: disguised as an item (it sits still looking like a scroll, a ring and so on). It reveals itself when you attack it (`wait! That's a mockling!`); that blow does not hit. A potion of monster detection or a scroll of aggravate monsters also reveals it.
- **nymph**: when her attack hits, she steals one magic item you are not using and vanishes (shown as in `she stole a scroll of identify!`).
- **orc**: if there is a pile of gold in the same room, it goes for the gold before you.
- **rust-beetle**: its attack does no damage, but each hit rusts the armor you wear and makes its armor class 1 worse. Leather armor does not rust. A ring of maintain armor prevents the rust (`The rust vanishes instantly`).
- **troll / vampire**: regenerate, recovering a little HP every turn.
- **ur-vile**: when it comes into view, meeting its gaze may confuse you for about 20–40 turns (`the ur-vile's gaze has confused you`).
- **vampire**: when its attack hits, there is a 30% chance it drains your life (`you suddenly feel weaker`). Your maximum HP drops by 1–5, and your current HP by the same amount.
- **wraith**: when its attack hits, there is a 15% chance it drains one experience level. Your maximum HP also drops by 1–10. Being drained with no experience left kills you.

## Traps

Traps are hidden in the floor and cannot be seen. Stepping on one reveals and triggers it; after that it is shown as `^`. You can be caught by a found trap any number of times.

- Deeper levels have more traps.
- Searching (`s`) may find hidden traps, doors and passages around you.
- `^` with a direction tells you the name of a found trap on that square.
- Apart from traps, a door or part of a passage may be hidden in a wall (hidden doors and passages). Find them by searching, or reveal them with a scroll of magic mapping.
- You are not caught by traps while levitating.

| Trap | Effect and message |
|---|---|
| trap door | Drops you to the next level. `you fell into a trap!` |
| bear trap | You cannot move from the spot for about 3 turns. `you are caught in a bear trap` |
| sleeping gas trap | You sleep for a few turns while only the monsters move. `a strange white mist envelops you and you fall asleep` |
| arrow trap | An arrow flies at you and does 1d6 damage if it hits. `oh no! An arrow shot you`. If it misses, the arrow lands on the floor. `an arrow shoots past you` |
| teleport trap | Sends you to a random place on the level (no message) |
| poison dart trap | If it hits, you take 1d4 damage and may lose 1 Str (prevented by a ring of sustain strength). `a small dart just hit you in the shoulder`. If it misses: `a small dart whizzes by your ear and vanishes` |

## How the game works

### Combat

- **To hit**: the attacker rolls "d20 + to-hit bonus + strength bonus" and hits if the result is at least "(20 − attacker's experience level) − defender's armor class". Defenders with a low (tough) armor class are harder to hit, and higher levels hit more easily. Your to-hit bonus is your weapon's to-hit bonus plus any rings of dexterity.
- **Damage**: the weapon's dice are rolled, and the damage bonus plus strength and ring bonuses are added. Higher strength means more damage.

### Experience and levels

- Killing a monster gives you its experience value. At certain totals you go up a level (`welcome to level N`) and your maximum HP rises by "levels gained × d10". The highest level is 20.

| Level | Experience needed | Level | Experience needed |
|---|---|---|---|
| 2 | 10 | 11 | 5,120 |
| 3 | 20 | 12 | 10,240 |
| 4 | 40 | 13 | 20,480 |
| 5 | 80 | 14 | 40,920 |
| 6 | 160 | 15 | 81,920 |
| 7 | 320 | 16 | 163,840 |
| 8 | 640 | 17 | 327,680 |
| 9 | 1,280 | 18 | 655,360 |
| 10 | 2,560 | 19 | 1,310,720 |
| 20 | 2,624,400 | | |

- HP recovers slowly on its own during quiet turns with no fighting. The rate depends on your experience level (at level 7 or below, 1 HP every "21 − 2 × level" turns; at level 8 or above, after 3 quiet turns, 1 to (level − 7) HP every turn). A ring of regeneration adds 1 more every turn.

### Hunger and eating

- An internal clock of "steps left" (about 1300 at the start, at most 2000) goes down with every action. Some rings make it go down faster while worn; a ring of slow digestion offsets this. While you hold the Amulet, the normal countdown stops (the effects of rings remain).
- At 300 left, `you are starting to get hungry` is shown and `Hungry` appears on the status line; at 150, `you are starting to feel weak` and `Weak`.
- At 0 or below you faint from time to time (`You faint`; you cannot move for a few turns) while only the monsters move. About 850 more turns without eating and you starve to death.
- Eating food restores the clock by a large amount (up to 2000).

### Status conditions

| Condition | Effect |
|---|---|
| Blind | You see nothing but your own square. A potion of healing cures it |
| Hallucinating | Monsters look like random letters and items like random symbols. A potion of poison or extra healing cures it |
| Confused | You move in random directions. A careful run then stops only under the normal conditions |
| Levitating | You cannot pick things up, are not caught by traps and cannot go down stairs. A flytrap cannot hold you |
| Hasted | Monsters move only every other turn |
| Asleep, paralyzed or held | Only the monsters move meanwhile (caused by a scroll of sleep, a sleeping gas trap, a potion of paralysis, the gaze of an evil eye, a bear trap or a flytrap's hold) |

## Options screen (`o`)

`o` shows the list of settings. Choose an item with a letter key (a–f): yes/no items toggle at once, and Name and Fruit are edited by typing (BS erases). SPACE or ESC leaves. Changes take effect in the current game right away, and the settings are stored on the game disk and loaded at the next boot.

| Key | Item | Meaning |
|---|---|---|
| a | Terse output | Shorter messages |
| b | Show position only at end of run | Do not show a run as it goes, only where it stops (jump) |
| c | Ask me about unidentified things | When you use an unidentified item, ask whether to give it a name (askme, default yes) |
| d | Follow turnings in passageways | Follow turnings in passages automatically while running (passgo, default yes) |
| e | Name | The default name used at startup (default rogue). Editing it also changes the name in the current game. It is the name engraved on the score and the tombstone |
| f | Fruit | The name of the fruit (default slime-mold) |

## Saving and restoring

- `S` asks `save game? `; `y` saves. When saving is done, `Saved. Reset or switch off - the game resumes on the next boot.` is shown and the machine stops (it does not reboot, and keys are not accepted). Reset or switch off. The prompt may take about a second to appear. The save is written to a dedicated area of the game disk itself (there is only one save). If you cancel (`n` / ESC) or saving fails (`Save failed`), the game simply goes on.
- At the next boot, if there is a save, you are asked `Restore your last game? `. `y` resumes the game.
- **A save can be used only once**: it is erased when restored. If you answer `n` (or ESC) to the question at startup, the save is kept and you are asked again next time. You cannot go back to a save after dying.
- If the saved data is damaged, `Sorry, the saved game is damaged.` is shown and a new game starts.

## Quitting, death, winning and scores

- When the game ends, your score is entered in the Top Ten (the ten best). The scores are stored on the game disk. Your newly entered score is marked with `>` at the start of its line.
- Scores are shown as in `1  630  rogue: killed on level 1 by a hobgoblin.`: rank, score, name, outcome and the level reached.
- `Q` asks `really quit?` at once; `y` quits. The score is your gold as it is, and the entry says "quit".
- When you die, your score is your gold minus 10%. The tombstone appears, and under `REST IN PEACE` your name, your gold (shown as in `630 Au`), the cause of death and the year of your death are engraved, all at the same time as the tombstone is drawn (for where the year comes from, see "Differences from the original").
- Reaching the surface from level 1 with the Amulet wins the game. The score is your gold plus the total value of everything you carry. The Top Ten entry says "A total winner".
- After the game is over, press a key to reboot and start a new game.

## Differences from the original / known limitations

These are the differences from the original 5.2 and the limitations of this port that matter to players.

- **Careful running with Ctrl + direction is an addition not in the original** (a feel brought over from Clone II). Plain running with Shift and running with `f` work as in the original. Note that Ctrl+DEL is read as Ctrl+L and Ctrl+BS as Ctrl+H.
- **Running and counted repeats stop when you press a key** (following the rule of the Clone II port; in the original, keystrokes were just queued as type-ahead). The key that stops them is consumed and not taken as a command. Pressing the running direction (the repeated command) again does not stop them. A tap shorter than the interval between steps may be missed. DEL and CLR HOME are read as the same code as moving right, so they cannot stop a run or repeat to the right (use another key).
- **The name prompt at startup is an addition not in the original 5.2** (the original used the login name and did not ask). As in the Rogue 5.4.4 port, this port's sister line, you are asked `Who are you? ` at startup. The name you type applies to that game only; the default name can be changed only on the options screen.
- **Messages and prompts are shown by the rules of the Clone II port.** Notes such as a mistyped answer to a prompt are shown without `--More--`, and answered prompts are cleared. `--More--` also follows the Clone II port: only SPACE for a short moment after it appears, then a fresh press of any key, and running stops while it waits (in the original, only SPACE worked and running did not stop). Counted repeats do not stop at `--More--`. Only the timing of display and input has changed; the wording of messages and the game itself are as in the original.
- **Inventory order and letters work as in Rogue 5.4.4.** In the original 5.2, food always came first, a new kind went right after the food, and letters were given by position in the list, so the letters of later items shifted whenever you picked something up. In this port items are grouped by kind (in the kind's own order within it) and each item keeps its letter. At an item prompt you can also press `*` to choose directly from the list (the original only showed the list, and you then typed the letter back at the prompt). Letters may change across a save and restore.
- **The options screen is a list where you pick an item with a letter key** (the original edited the options one by one in turn). Of the original options, flush, step (the inventory display style) and file (the save file name) are not supported in this port.
- **Saving takes no file name.** It uses a single slot in a fixed, dedicated area. The original's rule of "at most one score per user" in the score list does not apply, and the scores are shown on the game screen followed by a wait for a key. After the game ends, there is no shell to return to: the machine reboots. After saving, it does not reboot but shows `Saved. Reset or switch off - the game resumes on the next boot.` and stops (as in the Rogue Clone II port).
- **Nine monsters are renamed from the original** (the letters are as in the original): E floating eye → evil eye, F violet fungi → flytrap, I invisible stalker → incorpreaper, M mimic → mockling, P purple worm → primewyrm, Q quasit → quillimp, R rust monster → rust-beetle, U umber hulk → ur-vile, X xorn → xenophage. Abilities, levels, experience values and so on are as in the original; only the names change, along with the messages and tombstone causes of death that contain them.
- **The options askme and passgo default to yes** (both are no in the original). Stored settings take precedence, so the defaults apply only when no settings have been stored yet. You can switch them on the options screen at any time.
- **The year on the tombstone is read from the machine's calendar clock (RTC) and engraved as a four-digit year** (the original showed two digits). Where the clock cannot be read, 1970 is shown.
- **The dungeon differs on every boot.** The original seeded its random numbers from "time + process ID"; on the PC-88 this is replaced by the jitter of the R register and a boot counter. For this, each boot makes a small write to the game disk (updating the counter). On a disk that cannot be written, the counter does not advance and the same dungeon may be repeated.
- **The number of call names (names you give with `c` or askme) is limited.** Because of internal memory, the limit is about nine with long names. Beyond the limit, the name is simply not kept; the game goes on as usual.
- **`!` (shell escape) does nothing.** It shows `[Press return to continue]` and returns. There is no wizard mode and no other UNIX-specific feature such as Ctrl-Z.
- The turn in which you pick up an item may pause for about 0.25 seconds, and a key pressed and released during that time may be missed (holding the key down works). A key pressed and released while a level is being generated, or before keys are accepted after the map appears (the first time a nearby monster is in view, this can take about 1.7 seconds), may also be missed. A waiting message is shown during generation, but not during the wait right after a teleport. During counted repeats, runs and resting, the waiting message may stay on screen (the next key clears it).
- After pressing `S`, the `save game? ` prompt takes about 1.2 seconds to appear (the `Q` confirmation appears at once).
- If the disk cannot be read, the game stops after a few retries. It never runs with damaged data.
- If you hold a letter key and tap BS, for example while typing your name, the erase may not work (release the letter key before pressing BS). GRPH + cursor key is treated as a plain cursor key, and Ctrl + cursor key at a direction prompt makes the prompt ask again.
- Booting takes a while (about 20 seconds). Going down the stairs to generate the next level also takes a few seconds. Most situations during play are sped up by caching in graphics VRAM, but the first time in each situation you may wait a little while the cache is loaded. Runs and flying objects are paced frame by frame so that they can be seen.
