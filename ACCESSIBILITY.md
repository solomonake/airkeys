# Accessibility

AirKeys is a piano-tiles rhythm game that runs in the browser. Notes fall down lanes and you strike them by flicking your fingertips in front of a webcam, or by tapping the lanes or pressing keys when the camera is not used. We aim for WCAG 2.2 Level AA in the menus, settings and results screens, and for gameplay that can be played without the camera. This is a goal, not a claim of conformance.

## Where things stand

Last reviewed: 2026-11-29.

This review was a code reading of `index.html`, `styles.css` and every file in `js/`, contrast ratios computed from the hex values in `styles.css`, the repo's own tests (`node --test`, 29 of 29 passing), and a fetch of the live site at https://airkeys-one.vercel.app, which served the same title and viewport tag as `index.html`. Nothing has been tested by hand yet: no keyboard-only pass, no screen reader pass (VoiceOver, NVDA, TalkBack), no test with switch access or voice control, and no check on a phone. The repo has no automated accessibility checks (no axe, Lighthouse or lint rules). The unit tests run in CI.

## Supported environments

- Browsers: Chrome, Edge and Safari 17 or later, as the README states. Chrome has the fastest hand tracking. No other browser has been tried.
- Where it runs: the live site above, or locally through `serve.command` or `python3 -m http.server 8417`. The camera only works over `localhost` or HTTPS.
- Input: a webcam with hand tracking (MediaPipe, on the device), or touch and mouse taps on the lanes, or the keyboard. `?touch=1` starts in touch mode; `?demo=1` turns on autoplay.
- Devices: desktop and laptop are the main target. The page has a mobile viewport and vibrates on hits on touch devices, but the README says phone touch behaviour still needs device checks.
- Assistive technology: none has been tested.

## Known limitations

Ordered by how much they block someone.

1. **Settings cannot be used with a screen reader.** The nine settings are built in `js/ui.js:253-313`. Their text is in a `<label>` with no `for`, so the select menus and sliders have no accessible name (`js/ui.js:258`). The four on/off switches are empty `<button>` elements with no text, no `aria-label` and no `aria-pressed`, so a screen reader announces "button" with no name or state (`js/ui.js:281-289`). The repo has no `aria-` attribute in any file. Workaround: none today, other than knowing the order on screen (Input, Lanes, Tile speed, Air latency trim, Camera visibility, then the four switches).
2. **Dialogs do not behave like dialogs.** Settings, How to play and Pause (`index.html:78`, `:111`, `:120`) are plain `div` overlays. Focus is not moved into them when they open, it is not kept inside, the page behind stays reachable with Tab, and Escape does not close Settings or How to play (Escape only toggles pause during a song, `js/game.js:67`, `:189-192`). Workaround: Tab forward to reach the panel's buttons; use Done or Got it to close.
3. **Gameplay feedback is visual only for screen reader users.** The game is drawn on a `<canvas>` with no text alternative (`index.html:19`). The hit grade (PERFECT, GREAT, GOOD, MISS), combo, score and accuracy change in `#judge`, `#combo` and the HUD with no live region (`index.html:58-64`), and the toast that reports camera and audio problems is not announced either (`index.html:135`, `js/ui.js:315-321`). You do hear your notes, and a miss plays a dull thud (`js/audio.js:207-208`). Results are plain text once the song ends.
4. **Pinch zoom is turned off.** The viewport tag sets `user-scalable=no` (`index.html:5`), and `html, body` have `overflow: hidden` (`styles.css:15`). People who need to enlarge text on a phone may be blocked. Workaround: browser zoom on desktop (Ctrl or Cmd and +) is not blocked by this tag.
5. **No reduced motion option.** There is no `prefers-reduced-motion` rule. Moving parts include the bobbing warm-up icon that loops forever (`styles.css:206-207`), the combo and grade pop animations (`styles.css:252-271`), card lift on hover (`styles.css:103-104`), lane flashes, particle bursts and confetti after an S or A grade (`js/game.js` `finish()`). The flashes are short and dim (24 percent opacity for 0.28 s, `js/render.js:292-301`) and no full-screen strobe was found. Workarounds in Settings: turn off Fingertip trails, set Camera visibility to 0 percent, turn off Accompaniment to remove the gold rain.
6. **Timing is fixed.** The hit windows are fixed at about 95, 175 and 260 ms (`js/config.js:53-58`). Tile speed (0.70x to 1.50x) changes how fast tiles fall, not the song tempo or the windows. Workarounds: keep Touch-the-tile assist on (the default), lower Tile speed, or use Demo autoplay to hear and watch a song first.
7. **Keys cannot be remapped.** Lanes are fixed to `D F J K`, `D F G J K`, `S D F J K L` (or `A` to `K` in Free Play), and the number keys 1 to 9 (`js/game.js:65-75`). In Free Play the keyboard can only reach the lower octave, because the upper octave depends on where a hand or tap is on screen (`js/game.js:76`, `:273`).
8. **Chords need two simultaneous strikes.** Songs include chord tiles that land in two lanes at once (`js/songs.js:427-459`). One mouse pointer or one switch strikes one lane per press (`js/game.js:56-63`), so single-pointer players will miss chord tones. Workaround: use two keys, or two fingers on a touch screen.
9. **Song cards repeat the same button names.** Every card has a button named "PLAY" and one named "▶" with the title "preview", with no song name in either (`js/ui.js:103-106`). With the "All" filter, a screen reader user hears 14 identical PLAY buttons. The genre chips also give no selected state beyond colour (`js/ui.js:76`).
10. **Camera input needs both hands, steady light and fine finger control.** This is the main way to play, and it will not suit everyone. See the next section for how to play without it.

## Playing without the camera

You do not need the camera, your hands or fine finger movement to play.

- On the warm-up screen, choose **Continue with touch / keys** at any time (`index.html:47`). The game also falls back to touch and keys on its own after 15 seconds if the camera or hand lock is not ready.
- In Settings, set **Input** to **Touch / keys** to stay in that mode.
- Open the game with `?touch=1` in the address to start in touch mode.
- In touch mode, tap or click a lane, or press the lane keys listed above.
- If the camera loses your hands for more than 2.4 seconds during a song, the game pauses and waits (`js/game.js:374-377`). It also pauses when the tab is hidden.

## What already works

- `html lang="en"` and a page title are set (`index.html:2`, `:6`); the live site serves the same title.
- Every control in the menus, pause, results and warm-up screens is a native `<button>` or `<select>`, so it can be reached with Tab and used with Enter or Space.
- No `outline: none` is used anywhere, so the browser's own focus ring is visible.
- Contrast on solid backgrounds passes AA. Main text `#eef2ff` on `#04050f` is 18.2:1. Muted text `#8b93b8` is 6.7:1 on the page and 6.1:1 on panels. Button text is 6.4:1 or more on every accent colour, and the grade colours are 7.3:1 or more. HUD text over the live camera feed could not be computed because the background changes.
- Hit grades are shown as words, not colour alone, and results list counts as text.
- Pause is available with Escape and the pause button, and the game pauses on its own when the tab is hidden or hands leave the frame.
- Video stays on the device and the camera turns off in the menu (`js/ui.js:65`).

## Expectations for contributors

These apply to people and to coding agents changing anything a player sees.

- Run `node --test` (or `npm test`) and keep it passing. It does not check accessibility.
- Tab through every screen you changed. Each control must be reachable, show a visible focus ring, and work with Enter or Space.
- Give every new control an accessible name. Do not add empty buttons; tie labels to inputs with `for` and `id`; give icon-only buttons an `aria-label`.
- Do not add `outline: none` without a visible `:focus-visible` style in its place.
- Check new text colours against the background they sit on: 4.5:1 for normal text, 3:1 for large text and control borders.
- Do not add new required camera or gesture actions. Anything you can do with hands must also work with taps and keys.
- New animations should respect `prefers-reduced-motion` once that rule exists, and nothing should flash more than three times a second.
- No automated accessibility tooling is set up yet. If you add it, document the command here.

## Reporting a barrier

Open an issue at https://github.com/solomonake/airkeys/issues and start the title with "Accessibility:". Add the `accessibility` label if you can; if you cannot add labels, the maintainer will add it.

You do not need to tell us about any disability. Screenshots or recordings are welcome but optional. These details help:

- what you were trying to do and on which screen (menu, warm-up, song, pause, results, Settings, Free Play)
- what happened, and what you expected
- your input method (camera, touch, mouse, keyboard, switch, voice)
- browser and version, operating system and device
- any assistive technology and its version, such as a screen reader or magnifier

## How we respond

AirKeys is maintained by one person, so this is what we can keep to:

- acknowledge a report within 5 business days
- triage it, with anything that blocks a whole task (starting a song, changing settings, playing without the camera) handled first
- keep the issue updated as work starts, ships or gets stuck
- ask you to confirm the fix works for you before closing the issue

## Ownership

This statement is maintained by the repo owner, SRL Studio. It is reviewed whenever a change to the screens or controls ships, and at least every 6 months.
