# AirKeys: play piano in thin air

[![Tests](https://github.com/solomonake/airkeys/actions/workflows/test.yml/badge.svg)](https://github.com/solomonake/airkeys/actions/workflows/test.yml)

A piano game you play with your bare hands. Your webcam follows your ten
fingertips. Notes fall toward a piano, and you hit them by tapping the air. A
faster flick plays a louder note.

**[Play it in your browser](https://airkeys-one.vercel.app)**

![Tiles falling onto a piano keyboard while Für Elise plays](docs/demo.gif)

*The game playing itself in demo mode, on touch input. No camera was used for this clip.*

## Run it

You need Python 3 and a browser. There is nothing to install or build.

```sh
git clone https://github.com/solomonake/airkeys.git
cd airkeys
python3 serve.py
```

Then open http://localhost:8417 and allow the camera when asked. On a Mac you
can double-click `serve.command` instead. Opening `index.html` directly does
not work, because browsers only give the camera to `localhost` or HTTPS pages.

No camera? Open http://localhost:8417/?touch=1 to play by touch or keyboard, or
http://localhost:8417/?demo=1&touch=1 to watch the game play itself.

## Your video stays on your machine

Hand tracking runs in the browser. The engine and its 7.8 MB model are in
`vendor/`, and no video is sent anywhere. If those files fail to load, the game
fetches the same engine and model from a public CDN. The hosted page also loads
Vercel's page-view and speed scripts.

## How to play

- Show your hands. Dots appear on your fingertips: gold for one hand, blue for the other.
- When a tile reaches the glowing line, flick a fingertip down in that lane.
- Low notes are on the left and high notes on the right.
- Clean flicks score PERFECT. Resting a finger on a tile still hits, up to GREAT. Turn this assist off in Settings.
- If your hands leave the picture, the game pauses and waits.
- By keyboard, use the number keys, or the middle letter row: `D F J K` on four lanes, `D F G J K` on five, `S D F J K L` on six.

**Free Play** turns the screen into an air piano. Raise your hand for the upper octave.

There are 14 songs: 11 arrangements of classical and traditional pieces, and 3 originals.

## How it works

The game is plain JavaScript with no framework, no build step and no packages:
about 121 KB of HTML, CSS and JavaScript, plus the hand-tracking engine.

| File | What it does |
|---|---|
| `js/hands.js` | MediaPipe finds the hands. A One-Euro filter steadies each fingertip, and a short prediction makes up for camera delay |
| `js/audio.js` | Builds the piano sound live with Web Audio. There are no audio files |
| `js/render.js` | Draws tiles, keys and glow from images prepared once, to keep each frame cheap |
| `js/game.js` | Timing, scoring, pausing and recovery |
| `js/songs.js` | The songs, written as notes |

## What happens when things go wrong

- **The camera is slow or refused.** You can continue with touch at once. After 15 seconds the game switches by itself.
- **You leave during camera setup.** A camera that is granted late is stopped, not attached to the game.
- **The tab is hidden.** Play pauses, and resumes only once sound is ready.

## Tests

With Node 22 or newer:

```sh
npm test
```

The tests run the real modules with stand-ins for the camera, sound and clock.
They cover the recovery cases above. They do not cover how well tracking works
on a real hand, how it sounds, or how touch feels on a phone.

See [ACCESSIBILITY.md](ACCESSIBILITY.md) for the accessibility review and
[LICENSE](LICENSE) for the licence. The hand-tracking files from Google have their
own licence, listed in [THIRD_PARTY.md](THIRD_PARTY.md).
