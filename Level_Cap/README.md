# Level Cap

Caps your characters' base level until the next story boss falls, and lets each character spend points on job and race slots. Beating a boss on the list raises the cap and the points, so the story's fights stay a challenge without grinding past them, and every build is a plan.

### Level cap

- A new game starts with a cap of 5. Each boss on the list raises it once beaten, and the cap is always the highest one you have reached, so beating a later boss early raises it straight away.
- EXP past the cap is lost, and EXP items have no effect at the cap. Menus show each level with its maximum (**Lv 1 / 5**, the cap for the base level), yellow once reached, and the status screen shows it (**25/25**) where it would show **COMPLETE**.
- No level is ever lowered. Companions who join above the cap, and levels the story sets itself (like the party lifted to 64 at the Great Decision), stay as they are; those characters gain no EXP until the cap passes them.

### Job and race points

- Every character has the points of the highest boss you have beaten (see the table below). They spend them on **slots**: each slot holds one job or race of its tier.

  | Tier | Job slot | Race slot |
  | --- | ---: | ---: |
  | Basic | 1 | 2 |
  | Intermediate | 2 | 4 |
  | Advanced | 4 | 8 |
  | Sealed | 6 | 12 |
  | Forbidden | 12 | 24 |

- One Basic job slot and one Basic race slot are free. A tier only takes slots once the story has opened it: Intermediate jobs at the Four bandits, Intermediate races at the Micaela event, Advanced at Salamander, Sealed at Garuda, Forbidden races at Kagetsumugi and Forbidden jobs at Uriela on the Chaos route.
- In the job change screen, pick a character and choose **Allocate**. ←/→ add or remove a slot of the tier under the cursor. A slot that holds a job or race can't be removed; reset instead. With the Mod Framework 0.2.2 or newer installed, Allocate opens the same dialog as a card of the **Level Cap** window, with **Reset** at the end of its list.
- A job or race takes a slot once it reaches level 2, and the one a character wears always does. A new one can only be taken while its tier has a free slot; the job change screen shows each tier's slots on its tab (**Basic 2/3**: two taken, three slots), greys out the rest and tells which tier is full.
- **Reset** in the same menu gives back every point. The character keeps one Basic job and one Basic race of your choice; all other jobs and races go, and so does every skill and ability a job or race teaches, Proofs included, unless the kept job or race teaches it. Learn the jobs and races again to get them back. The base level stays. Other Basic races the character had stay available at level 1, since a character can only ever take the Basic races they have had.
- With the [Mod Framework](https://mgqonline.org/mods/mod-framework) 0.2.2 or newer installed, the keybind **C** opens and closes the **Level Cap** window on the map while Job and Race Points is on; *Settings → Keybinds* moves it to another key. The window is also a button on the Mod Framework's **Bar**, by default at the bottom of the screen, while the Bar is on in *Settings → Mods → UI Additions*. The window shows a card per character with their face, the points their slots cost of those they have over a bar of them (orange when they cost more), the job they wear (green), the race (blue) and how many jobs and races they have mastered. Outside the Pocket Castle it shows your formation; inside it shows your formation on the first page and every other companion on the pages after it, which **Q** and **W** turn (**Q** and **R** in the Mod Framework's WASD layout), under a search that finds a companion by name, job or race. Cards that do not fit scroll. The arrows move between the cards and Up from the first row reaches the search. Confirm on a card opens the character's slots per tier and how many jobs and races they have mastered, where **Left** removes a slot and **Right** adds one (green: room left, yellow: full, red: more classes than slots; dim: not open yet), and **Reset** at the end of the list resets them the same as in the job change screen, once you confirm. Cancel closes it.
- The mod remembers how many jobs and races of each tier a character has ever mastered. Taking up a job or race in such a tier masters it at once, until that count is reached again, so a reset never means grinding the same levels twice. **Allocate** shows the count per tier.
- Jobs and races from the story, like those Luka gets at the Micaela event, take slots too. If a tier then holds more than its slots, it shows in orange, in red in the Mod Framework's dialog, and takes nothing new until you add slots or reset.
- The final battle of the Chaos route lifts the level cap and gives 50 more points; the slots still apply.
- Whether a boss is beaten comes from the game's own story switches and variables, the same ones that open its rematch in Hades. Saves from before you installed the mod get the cap and points they have earned.

**When you install it, every character in your party and in the Pocket Castle spends their points once**, and so does each companion when they join: they keep their worn job and race (or a Basic one where the points can't pay for it), then a job and a race by turns, each time the highest tier their points still pay for, until the points run out. A job or race only stays together with the jobs and races it requires, paid for with them, and goes if one of those is missing. The jobs and races the points don't cover go, with the skills and abilities only they taught; everything they had mastered still counts toward instant mastery. A Reset afterwards gives all the points back to spend yourself.

## Options

**Level Cap** in the mod options (*Settings → Mods* with the [Mod Framework](https://mgqonline.org/mods/mod-framework)) turns the cap on or off, and **Job and Race Points** below it the points and slots. Both are on by default and are kept in each save.

## Bosses

The cap and the points after beating each boss, and which tiers it opens. Boss Level is the boss's own level in the game. Bosses missing from the list, like side bosses, raise nothing. Some bosses count together: Uriela with Sariela, Ilias with Chaos Ilias, Alipheese with Chaos Alipheese, the late Black Alice with Idea Lukas, and Deus Ex Machina with Chaos. Beating one of them gives the higher row at once.

| Boss | Cap | Points | Opens | Boss Level |
| --- | ---: | ---: | --- | --- |
| Base | 5 | 1 | Basic jobs and races |  |
| **Part 1 · Ilias Continent** | | | | |
| Four bandits | 10 | 2 | Intermediate jobs | 4 |
| Queen Harpy | 15 | 3 |  | 7 |
| Morrigan | 18 | 4 |  | 14 |
| **Part 1 · Natalia Region** | | | | |
| Micaela event | 20 | 5 | Intermediate races | - |
| **Part 1 · Safina Region** | | | | |
| Adramelech | 25 | 6 |  | 24 |
| **Part 2 · Noah Region** | | | | |
| Alma Elma | 30 | 9 |  | 26 |
| **Part 2 · Infiltration** | | | | |
| Lilith | 35 | 12 |  | 34 |
| **Part 2 · Gold Region** | | | | |
| Salamander | 40 | 15 | Advanced | 39 |
| **Part 2 · All Out War** | | | | |
| Queen Elf | 43 | 18 |  | 43, 44 |
| Queen Mermaid | 45 | 21 |  | 45 |
| Spider Princess | 47 | 24 |  | 46 |
| Queen Vampire | 50 | 27 |  | 46 |
| **Part 2 · Orbs and Snow Continent** | | | | |
| Black Alice | 65 | 30 |  | 80 |
| Sonya Chaos | 55 | 33 |  | 54 |
| **Part 3 · Before the Great Decision** | | | | |
| Garuda | 60 | 37 | Sealed | 57 |
| Tamamo | 61 | 41 |  | 62 |
| Erubetie | 62 | 45 |  | 63 |
| Granberia | 63 | 49 |  | 64 |
| Great Decision | 65 | 53 |  | 64 |
| **Part 3 · Angelic Dominion route (Alice)** | | | | |
| Heaven's Gate | 67 | 57 |  | 65 |
| Gabriela | 70 | 61 |  | 72 |
| Uriela | 75 | 65 |  | 73 |
| Sariela | 78 | 69 |  | 75 |
| Laplace | 80 | 73 |  | 80 |
| Metatronne | 83 | 77 |  | 82 |
| Zion | 85 | 81 |  | 83 |
| Cosmos | 90 | 85 |  | 90 |
| Aži Dahāka | 95 | 89 |  | 92 |
| Marcellus and Black Alice | 95 | 93 |  | 95 |
| Doppel Lukas and Lucifina | 100 | 97 |  | 97 |
| Micaela | 105 | 101 |  | 110 |
| Ilias | 115 | 105 |  | 110 |
| Chaos Ilias | 120 | 109 |  | 120 |
| **Part 3 · Monster Realm route (Ilias)** | | | | |
| Queen Eva | 67 | 57 |  | 69 |
| Kanon | 70 | 61 |  | 70, 71 |
| Kanade | 75 | 65 |  | 76 |
| Tamamo | 80 | 69 |  | 80 |
| Tamamo | 83 | 73 |  | 83 |
| Minagi | 85 | 77 |  | 86 |
| Kagetsumugi | 90 | 81 |  | 91 |
| Hiruko | 95 | 85 |  | 95 |
| Black Alice | 95 | 89 |  | 97 |
| Doppel Lukas and Lucifina | 100 | 93 |  | 97 |
| Saja | 105 | 97 |  | 110 |
| Alipheese | 115 | 101 |  | 110 |
| Chaos Alipheese | 120 | 109 |  | 120 |
| **Part 3 · Chaos route (start, fixed order)** | | | | |
| Kagetsumugi | 125 | 114 | Forbidden races | 122 |
| Angolmois | 130 | 119 |  | 128 |
| **Part 3 · Chaos route (free order, sorted by level)** | | | | |
| Greedy Papi | 135 | 124 |  | 130, 132 |
| Gabriela and Kanon | 135 | 129 |  | 132 |
| Uriela | 135 | 134 | Forbidden jobs | 134 |
| Kanade | 140 | 139 |  | 137 |
| Hiruko | 140 | 144 |  | 137 |
| Magatsu-Omikami | 145 | 149 |  | 141 |
| Apiro Lagos | 147 | 154 |  | 141 |
| Zion and Laplace | 151 | 159 |  | 143 |
| Sigrdrifa | 153 | 164 |  | 145 |
| Singularity | 155 | 169 |  | 147 |
| Four spirits | 160 | 174 |  | 153 |
| Saja | 168 | 179 |  | 158 |
| World Drown | 175 | 184 |  | 172 |
| Cosmos | 180 | 189 |  | 177 |
| No Life King | 185 | 194 |  | 178, 183 |
| Angolmois | 190 | 199 |  | 184 |
| Hiruko, Kanon, Kanade | 195 | 204 |  | 190 |
| Baal Zebub | 203 | 209 |  | 194 |
| Sin vessels | 210 | 214 |  | 195, 198, 201, 202, 203, 204, 205 |
| Eva of the Sins | 213 | 219 |  | 210 |
| Seven Deadly Sins | 215 | 224 |  | 211 |
| The All-Knowing | 220 | 229 |  | 218 |
| Agaliarept | 225 | 234 |  | 218 |
| Echidna Queen | 228 | 239 |  | 220 |
| Cthulhu | 230 | 244 |  | 227 |
| Dimensional Eroder | 235 | 249 |  | 233 |
| Star Eater | 240 | 254 |  | 235 |
| Black Alice | 245 | 259 |  | 240 |
| Idea Lukas | 250 | 264 |  | 242 |
| EX Sonya | 255 | 269 |  | 245 |
| Koron | 260 | 274 |  | 250 |
| **Part 3 · Chaos route (finale, fixed order)** | | | | |
| Goddess, Demon, Fiend | 275 | 279 |  | 270 |
| World Breaker, Judgement | 285 | 284 |  | 280 |
| Deus Ex Machina | 300 | 289 |  | 290 |
| Chaos | - | 339 |  | 300 |

## Requirements

The [Mod Framework](https://mgqonline.org/mods/mod-framework) is optional. Without it, the mod works the same and its options are in the Mod Config Menu or at the end of the game's Config menu, but there is no Level Cap window. The Level Cap window needs the Mod Framework 0.2.2 or newer; with an older one there is no window, and the job change screen shows the mod's plain slots window. It comes on its own, not with the Collection or MGQ Online: install it as its page says.

## Install

1. Install the community's mod loader: the `Patch.rb` from [*Patch.rb (enable Type 1 mods)*](https://mgq.miraheze.org/wiki/Paradox_mods#Patch.rb_(enable_Type_1_mods)) on the MGQ wiki, in your `Patch` folder. If you already use other Patch folder mods, you have it.
2. [Download `Level_Cap.rb`](https://github.com/Pauliinchen/MGQ-Paradox-Mod-Collection/releases/latest/download/Level_Cap.rb) and put it into the `Patch` folder.

To uninstall, delete `Patch\Level_Cap.rb`. Your levels, jobs and races stay as they are; jobs and races a reset took away don't come back.

## Compatibility

Tested on 3.06 with the English translation.

The mod replaces no game methods. It runs alongside these, leaving what they do unchanged, and hooks them once the first scene starts, so it also wraps the versions the newer translation's plugins define:

- `Game_Actor#max_level`, to hold the base level at the cap
- `Game_Map#need_refresh=`, to notice when the story moves on
- `Game_Interpreter#level_adjust` and `#command_316`, so levels the story sets go past the cap
- `Foo::JobChange::Window_ClassName#class_change_enable?`, to grey out jobs and races of a full tier
- `Foo::JobChange::Window_Popup#make_command_list` and `#window_height`, for Allocate and Reset
- `Scene_JobChange#start`, `#create_popup_window` and `#process_class_ok`, and `Scene_Map#start`, to reset newly met characters, open the allocation and master a job or race as it is taken up
- `Foo::JobChange::Window_ClassType#draw_item`, `#command_name` and `#update`, for the counts on the tier tabs
- `Foo::JobChange::Window_ClassStatus#draw_status`, and `#draw_page_title` of the translation's paged job details, to tell which tier is full
- `#draw_actor_level` of `Window_Base` and of every window that draws levels its own way, to show each level with its maximum
- `Window_Base#draw_actor_simple_status` and `#draw_text`, to show the cap on the status screen and make room for the maximum
