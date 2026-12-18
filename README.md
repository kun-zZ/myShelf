# myShelf

A cozy, hand-drawn digital room: a wobbly "Squigglevision" shelf full of little objects, a window that follows the time of day and weather, a lofi radio, a sleepy cat, and an avatar working at a desk. Use it as a browser homepage or an idle tab.

It is a single static HTML file. There is no build step, no framework and no backend.

## Features

**The shelf**
- Three shelves with 11 kinds of items: books, clock, dried flowers, photo frame, toy car, brick, action figure, candle, plant, radio and cat.
- Most items come in several designs. Use the arrows in the tray to browse them before placing an item. The clock has 5 designs, including two digital ones, and the cat has 4 colors.
- Drag items around in edit mode. They snap to the shelf boards and cannot be placed between or outside shelves.
- Click an item to interact with it:
  - Candle: lights or blows out the flame.
  - Radio: plays or pauses music.
  - Cat: meows or purrs, and sometimes opens one eye.
  - Everything else: cycles through pastel colors.

**The room**
- A window with a moving sun and moon, stars, clouds and rain.
- Room lighting that follows the time of day. Lit candles glow at night.
- A time slider to preview any hour, and a "Live time" button to return to the real time.
- Weather modes: clear, cloudy, rain, and auto (live local weather).
- Pastel wall colors, a wooden floor, a rug and a plant.
- An optional info panel in the top-left corner showing the time and weather. It can be set to Card, Minimal or Off, with a 24-hour option.

**The avatar**
- Sits with their back to us at a desk with a laptop, a lamp and a mug.
- Customize skin tone, hair style (short, long or bun), hair color and shirt color.
- Four modes: Work, Nap, Eat and Laze.

**Music**
- Lofi is generated live in the browser with the Web Audio API. No audio files are needed.
- Tap the **Lofi** button to cycle through 6 beats: Rainy Day, Late Bus, Cafe Jazz, Slow Night, Sunny Side and Cassette.
- Add your own song with **Add song**.
- The radio has a small screen that scrolls the current beat or song name.
- Music starts on the visitor's first click or keypress outside the control bar. Browsers do not allow audio before the visitor interacts with the page.

**Look and feel**
- An animated SVG displacement filter makes outlines wobble a few times a second, which gives the Squigglevision effect.

## Usage

- Click the **pencil** button to open the editing drawer. It contains the item tray, wall colors, character look, and the info panel options. It also turns on dragging.
- With the drawer closed, only the controls for character mode, weather, time and music remain.
- Your layout, colors, avatar and settings are saved in the browser's `localStorage` under the key `shelf1`. Each visitor sees their own shelf.

## Project structure

```
index.html     the whole app: HTML, CSS and JavaScript
sounds/        optional cat sound files (cat1.mp3 ... cat5.mp3)
README.md
```

Inside `index.html`, the JavaScript is organized in this order:

| Section | What it holds |
| --- | --- |
| `ITEMS`, `ART`, `VAR` | Item names, default colors and the SVG drawings for every design |
| Tray and shelf | The item tray, dragging, snapping to shelves and click actions |
| Time, sky and light | The sun and moon, sky colors, night dimming and the info panel |
| Rain | The rain animation on the window |
| Audio | The lofi generator, the `BEATS` presets and the rain sound |
| Player | Play and pause, adding songs, the radio marquee and the cat sounds |
| Controls | The pencil drawer, weather button, wall colors and swatches |
| Avatar | The `me()` function that draws the character |

## Customizing

- **Item drawings:** Each design is a function that returns SVG shapes on a 100×100 canvas. To change one, edit its shapes in `ART` or `VAR`. Keep `${c}` as a fill if you want the click-to-recolor to keep working.
- **New design for an item:** Add another function to that item's array in `VAR`. The tray arrows pick it up automatically.
- **Avatar:** Edit the `me()` function. Hair, shirt and skin come from the `hr`, `sh` and `sk` values, so recoloring still works.
- **Colors:** The pastel palettes are `WALLS`, `HAIRS` and `SHIRTS`.
- **Beats:** Each entry in `BEATS` sets the tempo, chord progression, melody notes, drum pattern and swing. Add an entry to add a beat.
- **Wobble strength:** Change the `scale` value on the `feDisplacementMap` in the `#sq` filter at the top of the page.

## Browser notes and limitations

- Audio cannot start until the visitor clicks or presses a key.
- Live weather uses Open-Meteo and the browser's location permission. If either is unavailable, the page stays on clear weather.
- Songs added with **Add song** are played from the visitor's own device. They are not uploaded or saved.
- Layouts are stored per browser, so they do not sync across devices.
- The page has not been tested across all browsers. The wobble filter on HTML elements may look different in Safari.

## Ideas for later

- Turn uploaded photos into Squigglevision-style items.
- Redraw the avatar from a sketch or reference image, with blinking, breathing and head-bobbing animations.
- Add more item designs and seasonal decorations.
- Use the YouTube player to embed a live lofi stream as an extra music source.
