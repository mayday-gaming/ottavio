<div align="center">

<a href="https://mayday-gaming.github.io/ottavio/"><img src="docs/cover.jpg" alt="Ottavio the cat in the streets of ancient Rome, painted in watercolour" width="860"></a>

# Ottavio

**Er Gatto de Roma: a tabby cat wanders ancient Rome, rebuilt at real scale.**

[![Play in your browser](https://img.shields.io/badge/▶_play-in_your_browser-b5713f?style=for-the-badge)](https://mayday-gaming.github.io/ottavio/)

![version: 0.1.0](https://img.shields.io/badge/version-0.1.0-3f8f88) ![platform: phone + desktop](https://img.shields.io/badge/platform-phone_+_desktop-555) ![language: Italian](https://img.shields.io/badge/language-Italian-555)

</div>

Ottavio is a tabby cat from Largo Argentina. In this watercolour game he roams ancient Rome, where streets and monuments stand in their real places, at a scale of 1:1.

**Chapter I: the Colosseum and the Imperial Fora.**

## Features

- Bring the six lost kittens back to Sora Ninetta, the cat lady at the foot of the Cordonata
- Beg tourists for titbits with a purr, or steal them (watch out for the traffic wardens and the dogs)
- Chase away the seagulls that steal your food
- Race Er Gladiatore from the Colosseum to the Circus Maximus
- Discover 18 places of ancient Rome
- Spend your titbits at the Bottega de Ottavio on powers and accessories

## Controls

- **Tap** a point on the map and Ottavio goes there by himself, around obstacles.
- **Hold and drag** to steer him like a joystick.
- **Tap a roof** to climb it; from the roofs you can jump to the next ones.
- The **red button** jumps, steals or challenges, depending on what is around.
- Keyboard: `WASD` or arrows to walk, `Space` for the action, `Z` to zoom, `N` for the time of day.

## Run it locally

The whole game is a single `index.html` with no dependencies and no build step: download it and open it
in a browser, or serve the folder.

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```

Progress is saved in the browser.

## Built with

- One `index.html`: Canvas 2D with a tile map and cached sprites, A* pathfinding, Web Audio

## Changelog and authors

- What changed in each version: [CHANGELOG.md](CHANGELOG.md)
- Who made what, and the work by others it uses: [AUTHORS.md](AUTHORS.md)

---

<div align="center">

<sub>Part of <a href="https://mayday-gaming.github.io/"><b>Mayday Gaming</b></a>, hand-made games that run in the browser · made by <a href="https://github.com/its-me-mayday">Luca Maggio</a></sub>

</div>
