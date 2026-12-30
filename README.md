# ZAKOV

A retro pixel-art extraction shooter that runs in the browser, inspired by ZERO Sievert.

The reactor went up years ago. You are a hunter living in a bunker under Zakov. Go out, loot, come back alive. Die out there and everything you carried is gone.

**[Play it in your browser](https://underscorelog.github.io/zakov/)**

![Title screen](screenshots/01-title.png)

| | |
|---|---|
| ![Forest firefight](screenshots/02-forest-firefight.png) | ![Firefight in the industrial area](screenshots/03-industrial-anomaly.png) |
| ![Camp at dusk](screenshots/04-camp-dusk.png) | ![Loadout and stash](screenshots/05-stash.png) |
| ![Perks](screenshots/06-perks.png) | ![Choosing a map](screenshots/07-deploy.png) |

## Features

- **Extraction loop**: raid a procedurally generated map, loot containers and bodies, reach a green extraction zone. Your stash in the bunker is safe; your carried gear is not. Closing or reloading the page during a raid counts as a death.
- **3 maps**: Forest (low threat), Makeshift Camp (medium), Industrial Area (high). Each raid has a new layout, and some raids happen at dusk.
- **Rising threat**: after 2 to 2.5 minutes the first patrol picks up your trail, then a stronger one comes every minute. At an exit you fire a flare and hold the zone for 12 seconds until the truck comes. Everyone nearby sees the flare, and the truck waits while an enemy stands in the zone.
- **Nothing is instant**: containers give up their items one by one while you stand still, and bandages, medkits and food take 1 to 3 seconds. Firing stops the treatment and keeps the item, a hit closes the search.
- **Enemies with senses**: bandits, scavs and Crimson Corp. soldiers see in a cone, hear gunshots and footsteps, alert their squad and flee when badly hurt and alone. They have magazines and must reload, which is your chance. Bandits run for cover and search where they last saw you, Crimson soldiers also flank and keep your cover under fire. Wolves circle you and attack in turns.
- **Survival**: health, stamina, hunger, bleeding, radiation zones, fire and electric anomalies (with artifacts nearby).
- **Gear**: 6 weapons, ammo calibers, armor classes vs. penetration, helmets, weapon condition, carry weight.
- **The bunker**: stash, Barman shop, paid repairs, medic, XP and levels (+2 HP each, up to +30). **Perks**: a point every 4 levels, 8 at most, for 15 perks in three branches (Soldier, Scout, Survivor). Four permanent upgrades with three levels each: faster searching, faster healing, later patrols with a faster truck, cheaper repairs. Progress is saved in your browser.
- **Economy**: the Barman pays 30% of the value for goods, 20% for supplies and 15% for guns and armour, so found guns are for using.
- **Jobs**: five one-time favours, plus three open contracts (kill, bring, extract) that are replaced as you finish them.

## Retro rendering

- The world is drawn into a low-resolution buffer (16px tiles) and upscaled with hard, integer pixels.
- All art is generated in code at startup: pixel sprites, pines, walls, props, menu icons, and a bitmap font. There are no image files.
- The ground is painted as one picture per raid: noise-bent borders, five tones per material, a different soil on each map.
- One sun: trees, walls, people and beasts cast shadows, and cloud shadows drift over the map.
- 3/4-view buildings in logs, brick or concrete. Roofs stay closed until you have looked inside.
- Fog in three steps: in sight, remembered, never seen. Enemies show only in sight, crates once you have seen the spot.
- Coloured light map at dusk with a flashlight cone, CRT scanlines (toggle with `C`).
- Blood and brass casings stay on the ground for the whole raid.

## Controls

| Key | Action |
|---|---|
| `W A S D` | move |
| `Shift` | sprint |
| Mouse / `LMB` | aim / fire |
| `R` | reload |
| `E` / `F` | search, pick up / take all |
| `Tab` | backpack |
| `1` / `2` | switch weapon |
| `Q` / `H` / `G` | bandage / medkit / eat |
| Click / double click or right click on an item | see it / move, equip, use, buy or sell it |
| `Esc` | close panel, pause |
| `M` | sound on or off |
| `C` | toggle CRT filter |

Keys go by their place on the keyboard, so `W A S D` is `Z Q S D` on a French layout. Chrome and Edge show the right letters in the game. The game pauses by itself when the window loses focus.

## Run locally

It is a single `index.html` with no build step and no dependencies. Open it in a browser, or serve the folder with any static server.

The only external request is Google Fonts (Press Start 2P and VT323) for the menus. Without a connection, the menus fall back to a monospace font and the game still works.

## Credits

- Inspired by [ZERO Sievert](https://store.steampowered.com/app/1782120/ZERO_Sievert/) by CABO Studio. This is an unofficial fan project, not affiliated with it.
- Sounds are CC0 recordings: [Kenney](https://kenney.nl) (Impact, Interface and Casino packs), [BigSoundBank](https://bigsoundbank.com) by Joseph Sardin (twigs, grapefruit, coin, night), and "Well Done" by [qubodup](https://opengameart.org/content/well-done). Gunshots, the growl, the Geiger counter and the extraction beep are still made in code.
- Fonts: [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) and [VT323](https://fonts.google.com/specimen/VT323), SIL Open Font License.
