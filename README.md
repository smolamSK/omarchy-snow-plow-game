# Snow Plow

A relaxing 3D snow plow simulator for [Omarchy](https://omarchy.org) Game Vibes. Clear a snowy village at your own pace: no timer, and no way to lose.

![Plowing a crossroads at night](screenshot.jpg)

## Install

```bash
omarchy games vibes install https://github.com/smolamSK/omarchy-snow-plow-game.git
```

Or open the Omarchy menu, choose **Install > Gaming > Game Vibes**, and paste the same address.

Get later versions with `omarchy games vibes update`.

## What's in it

- Snow that is cut, carried, pushed aside and piled up by the blade, and drags on the truck
- Roads, driveways and parked cars to work around, starting from the plow garage
- Levels that add something new: roadside cars, mailboxes that break, then a crossroads
- Time of day, weather up to heavy snowfall, and truck lights for night plowing
- Five views: behind, high, top down, cabin and blade side
- Progress saved for each village, and a level picker on the title screen
- A level editor for making your own villages
- Colours that follow your Omarchy theme

## Controls

| Key | Action |
| --- | --- |
| Arrows or WASD | Drive and steer |
| Space | Start; blade up or down |
| J / L | Turn the blade |
| F | Truck lights |
| T / E | Time of day / weather |
| C, or 1 to 5 | Change view |
| R | Back onto the road |
| Esc, then Q | Pause, then back to Game Vibes |
| ← → / B | Pick a level / open the level editor (title screen) |
| M / H | Sound / all controls |

## Level editor

Press **B** on the title screen. Drag the road, houses, cars and garage around the map, then press **Play**. Problems are circled on the map.

![The level editor](editor.jpg)

Made with three.js, which Game Vibes provides. The whole game is one file, `index.html`.

## License

[MIT](LICENSE)
