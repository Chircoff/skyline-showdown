# Skyline Showdown

**English** | [Italiano](README.it.md)

A rooftop artillery duel in the browser, inspired by the classic DOS game Gorillas. Two characters stand on the roofs of a city and take turns throwing at each other, reading the wind and blowing holes in the buildings. There are four worlds, each with its own characters, weapons and music.

**[Play now](https://chircoff.github.io/skyline-showdown/?lang=en)** on a computer or a phone, with nothing to install.

![Two snowmen on the roofs of a Christmas city, with power-ups floating in the sky](images/christmas.jpg)

## Contents

- [How to play](#how-to-play)
- [Game flow](#game-flow)
- [Inside a turn](#inside-a-turn)
- [Power-ups](#power-ups)
- [The four worlds](#the-four-worlds)
- [The CPU opponent](#the-cpu-opponent)
- [How it works](#how-it-works)
- [Screens and phones](#screens-and-phones)
- [Run it locally](#run-it-locally)

## How to play

Each character starts a round with 100 HP. Whoever brings the other to zero wins the round, and whoever wins the chosen number of rounds (2, 3 or 5) wins the match.

| Action | Mouse or touch | Keyboard |
| --- | --- | --- |
| Aim | Drag backwards on the field, like a slingshot | `↑` `↓` angle, `←` `→` power |
| Bigger steps | | Hold `Shift` for steps of 5 |
| Throw | Release | `Space` or `Enter` |
| Music on and off | Button in the corner | `M` |
| Change arena in the menu | Tap a thumbnail | `←` `→` |

While you aim, a dotted line shows the start of the trajectory and a panel at the bottom shows angle and power. The wind changes every turn: its direction and strength are at the top, in the middle.

The buildings are destructible. Every explosion carves a hole, and if the roof under your feet disappears you fall and take damage from the drop.

## Game flow

```mermaid
flowchart TD
    L[Loading] -->|Start| M[Menu]
    M -->|Play| R[Round intro]
    R --> T[Turn]
    T --> T
    T -->|K.O.| K{Has someone won the match?}
    K -->|No| R
    K -->|Yes| V[Victory]
    V -->|Rematch| R
    V -->|Menu| M
```

**Loading.** The bar follows the real work: first the fonts, then the previews of the four worlds. The four characters jump while you wait. The IT/EN button in the top corner already switches the language here.

![The loading screen with the four characters](images/loading.jpg)

**Menu.** The game title takes centre stage, with the Play button right below. The arena strip shows the selected world, its characters, its weapon and its music, next to four thumbnails. Below are the options: mode (against the CPU or two players on the same device), CPU level, rounds to win and language. "How to play and power-ups" opens a short guide.

![The menu with the title, the arena strip and the options](images/home.jpg)

**Transitions.** A diagonal curtain in the world's colours sweeps across the screen between the menu, the rounds and the rematch, with the name of what comes next.

**Victory.** The winner bounces on a glass panel, its name builds up letter by letter, and confetti rains down.

![The victory screen with the final score and confetti](images/victory.jpg)

## Inside a turn

A round is a small state machine. The state decides what gets updated on every frame.

```mermaid
stateDiagram-v2
    [*] --> Intro
    Intro --> Aim: camera settles
    Aim --> Flight: throw
    Flight --> Settle: every shot has landed
    Settle --> Aim: both standing, next player
    Settle --> KO: someone is down
    KO --> [*]
```

During a flight, every frame follows the same order:

1. **Wind and gravity:** they change the speed of every shot in the air.
2. **Power-ups:** a shot that touches a flying object picks up its effect.
3. **Characters:** a shot that reaches a character explodes on them, and counts as a direct hit.
4. **Buildings:** a shot that touches a building explodes and carves a hole.
5. **Falls:** characters left without a roof fall and land further down.
6. **Effects:** particles, camera shake, slow motion, comic words and the HUD.

### Damage

| Event | Damage |
| --- | --- |
| Direct hit | About 95 |
| Explosion nearby | Up to 40, less the further away you are |
| Mega shot | Everything × 1.5, with a much bigger explosion |
| Fall | Up to 30, depending on the height |

A direct hit also shows a comic word that changes with the world, such as SPLAT!, ZAP!, BOO! or KABOOM!

![A direct hit in the haunted city: the comic word, the damage and the shaking HUD](images/haunted.jpg)

## Power-ups

Now and then an object crosses the sky: a balloon with a present, a drone, a ghost or a hot-air balloon, depending on the world. Hit it with your shot and the shot changes on the fly.

| Power-up | Effect | How often |
| --- | --- | --- |
| Double shot | The shot splits in two | 30% |
| Mega shot | Bigger explosion, damage × 1.5 | 17% |
| Shield | Blocks the next hit you take | 14% |
| Triple shot | Three shots in a fan | 13% |
| Homing shot | Chases the enemy | 13% |
| Heal +30 | Gives you back 30 HP | 13% |

New objects appear every 4 to 9 seconds, at most two at a time, and often at the start of a round or a turn. When you pick one up, its name pops up at the top and time slows down for a moment.

![A triple shot in the Stone Kingdom](images/castle.jpg)

## The four worlds

| World | Characters | Weapon | Music |
| --- | --- | --- | --- |
| Christmas Night | Frosty and Blizzard, snowmen | Snowballs | Music box and sleigh bells, 128 BPM |
| Neon 2099 | Volt and Glitch, robots | Plasma orbs | Synthwave, 112 BPM |
| Haunted Night | Jack and Morty, pumpkin heads | Exploding pumpkins | Organ and theremin, 94 BPM |
| Stone Kingdom | Sir Ruby and Sir Sapphire, knights | Fireballs | Flute and lute, 108 BPM |

Each world has its own palette, light, typeface and things moving in the background:

- **Christmas Night:** snow, aurora, Santa's sleigh, shooting stars and a big lit-up tree.
- **Neon 2099:** rain, flying cars, an advertising blimp, searchlights and neon signs reflected on the ground.
- **Haunted Night:** fog, bats, lightning and a witch crossing the moon.
- **Stone Kingdom:** clouds, birds, falling leaves and a dragon flying past now and then.

![A plasma orb flying over Neon 2099](images/neon.jpg)

## The CPU opponent

The CPU simulates more than a thousand throws, with angles from 12° to 86° and power from 22 to 100, and keeps the one that lands closest to you. Then it adds an error that depends on the level:

| Level | Angle error | Power error |
| --- | --- | --- |
| Easy | up to ±10° | up to ±13 |
| Normal | up to ±5° | up to ±6.5 |
| Hard | up to ±1.8° | up to ±2.2 |

The error shrinks with every throw, down to about a quarter, so the CPU gets closer and closer, just like a person would. Before throwing, it slowly turns its arm towards the chosen angle.

## How it works

The whole game is one file, `index.html`: page, style and code. There are no images or audio files to download, because cities, characters, effects and music are generated by the code. Only the fonts come from Google Fonts.

| File | Purpose |
| --- | --- |
| `index.html` | The complete game |
| `README.md`, `README.it.md` | This page, in English and Italian |
| `images/`, `immagini/` | The screenshots in English and Italian |

### The city

The game world is 1600 × 900 points and is scaled to fit the screen. Each round builds a new city: buildings of random width and height, with the two characters on roofs near the edges and at least one tall building in between. Every building is drawn with its own details: windows lit at random, fire escapes, signs, battlements, ivy, snow.

The buildings live in an offscreen canvas, together with a mask that records which pixels are solid. An explosion erases a circle from both, so the hole you see is also the hole the physics feels.

### The graphics

Everything is drawn with the Canvas 2D API, in layers:

1. Sky and distant background, with a mid-distance city.
2. Moving background elements: aurora, blimp, witch, dragon.
3. The destructible buildings, with a separate additive layer for the glow of the windows.
4. Characters, power-ups, shots and particles.
5. Fog, bokeh lights, colour grading and vignette.

The camera follows the action: it zooms in at the start of a round, punches on explosions and slowly closes in on whoever is knocked out.

### The sounds

Music and effects are synthesised with the Web Audio API. Each world has a small sequencer with its own chords, melody, tempo and instruments, plus a shared reverb. Throws, explosions, power-ups, shields, landings and transitions all have their own sound.

### The languages

The game is in Italian and English. The language is chosen in this order: the `?lang=it` or `?lang=en` parameter in the address, the saved choice, the browser's language. If the browser is not in Italian, the game starts in English.

In the code the texts are written in Italian, and the `EN` dictionary at the top of the script holds the translations. The `_T()` function returns the right version. Switching happens on the fly, from the loading screen or the menu, without reloading the page: world names, characters, power-ups and every message change together.

### Effects and accessibility

Menus, buttons and screens are animated with CSS: cards tilting in 3D under the mouse, selectors with a sliding indicator, ripples on touch, banners built letter by letter. If your device asks for reduced motion, almost every animation is switched off, and so are the camera moves and the transitions.

### Saved data

Only the chosen language is saved, in the browser's storage, on your device. The game has no server and sends nothing to anyone. To download the fonts, the browser contacts Google Fonts.

## Screens and phones

The menu changes shape with the screen: on a phone in portrait the options stack up, in landscape the title gets smaller so everything fits in one screen. During a game the HUD becomes more compact.

<img src="images/phone-portrait.jpg" alt="The menu on a phone in portrait" width="300">

The battlefield is much bigger in landscape, so on a phone in portrait the game suggests rotating it. You can still play anyway.

![A game on a phone in landscape](images/phone-landscape.jpg)

## Run it locally

All you need is a small web server:

```bash
git clone https://github.com/Chircoff/skyline-showdown.git
cd skyline-showdown
python3 -m http.server 8000
```

Then open `http://localhost:8000`. Without an internet connection the game still works, with the system fonts.

The site is served by GitHub Pages: every change to the `main` branch goes live by itself shortly after.

---

A hobby project. Inspired by Gorillas, the artillery game that shipped with MS-DOS; all graphics, characters and music here are original.
