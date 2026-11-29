# The Fall of Lanka — build prompt

## Goal
You're turning this repository ("The Course of Empire", see [what.md](what.md)) into **"The Fall of Lanka"**, a
one-page website that tells Valmiki's *Ramayana* as one continuous film you scroll through: Ravana's golden Lanka at
its height, the war that burns it, and the silence after. It is the same experience, beat for beat, with a different
story:

- **Preloader.** On ink (`#0f0b08`), "Valmiki, the Ramayana" at the top and "The Fall of Lanka" in a thin frame in the
  middle; the counter 000 → 100 and the words "Rising", "Reigning", "Falling" while the films load. When full, the
  frame draws in to become **Enter**, with "Sound [on]" beside it and "Best on a large screen. Scroll slowly." below.
- **The hall.** After Enter the dark opens from the middle in spreading blots onto the three.js museum hall (marble
  floor with fog lying on it, plaster walls, columns, busts in niches, a rope on brass posts) with the painting of
  **Golden Lanka** in its gilded frame, lit from above. Dust drifts. Over it: "Valmiki, the Ramayana" / "The Fall of
  Lanka" bottom left, "Three paintings. One golden city. Its whole life in a single scroll." on the right, "About",
  the logo and "Sound [on]" along the top, "Scroll to step inside" bottom right. With a mouse, the cursor is a ring
  and dot that turns into "Please do not touch!" over the painting.
- **The dive.** Scrolling flies the camera low over the floor, climbs over the rope and goes straight on into the
  painting without stopping at the frame. The film's first frames are the painting seen from nearer and nearer, each
  laid over the canvas exactly where it belongs, so it never cuts. It starts to move, opening from the middle behind
  a ragged edge with a warm line of light.
- **The film** (24 fps frame sequences scrubbed by the scroll): noon over golden Lanka ("Golden Lanka", "The
  ten-headed king"), "Then the sea is bridged.", the war ("The War", "The giant who warned"), "And then the ten heads
  fall silent.", smoke and moonrise over the ruins ("Ashes", "The Ashoka tree"). The painting card (top right) and
  the chapter rail with three thumbnails (bottom left) follow along; either opens the original painting in an overlay.
- **The way out.** The camera pulls back out of *Ashes* into the same hall, now in ruins: "Every king believes he is
  the exception." and then **Watch again**. Scrolling on (or the button) rebuilds the hall, and at the very end the
  page is back at the top with no visible change: a circle.
- **Sound:** three ambient loops (court, war, night) cross-fade along the timeline; "Sound [on/off]" toggles them.
- Seven quality levels, `?q=0` fixes the best; phone, phone-sideways and tablet layouts; a note without WebGL 2.

**Every animation, scroll behaviour and effect comes from the engine already in this repo, unchanged**: the
preloader frame, the opening blots, the flight, the rope climb, the dive, the film's registration on the painting,
the ragged opening with its line of light, the lens (soft shade, bloom, floor fog, grain, dust), the weighted scroll
(never faster than 3.4× the film's pace), the card, rail, overlay, cursor, hint, the ruin and rebuild of the hall,
the seamless loop to the top, the sound cross-fades, the quality tuner and the reduced-motion fallback. Your work:

1. produce the assets listed in [Assets you must provide](#assets-you-must-provide), to the exact specs given;
2. swap the copy (`content3d.js`, `App.tsx`, `index.html`);
3. re-measure the film-dependent numbers in `hero3d.js` ([Re-measure on the new films](#re-measure-on-the-new-films));
4. check the result against [Done when](#done-when).

Do not touch anything else in `public/js/`, `public/css/` or `src/main.tsx`.

## Stack and setup
Unchanged from [what.md](what.md#stack-and-setup): Vite 8 + React 19 + strict TypeScript shell, the plain-JS engine
in `public/js/` with the vendored three.js r186, `npm run dev | build | lint | preview`.

## The story
Valmiki's *Ramayana*, seven books (kandas). The scroll covers the arc of one place, Lanka, as Cole's series covers
one city:

1. **Bala & Ayodhya Kanda.** Rama, eldest prince of Ayodhya, is exiled to the forest for fourteen years on the eve of
   his coronation. Sita, his wife, and Lakshmana, his brother, go with him.
2. **Aranya Kanda.** Ravana, the ten-headed king of Lanka, lures Rama away with a golden deer and carries Sita off in
   his flying chariot, the Pushpaka. The vulture Jatayu dies trying to stop him.
3. **Kishkindha Kanda.** Rama allies with the monkey king Sugriva; search parties go out in every direction.
4. **Sundara Kanda.** Hanuman leaps the ocean, finds Sita in the Ashoka grove refusing Ravana, and sets Lanka alight.
   **→ Chapter I, Gold (noon)**
5. **Yuddha Kanda.** The army of the forest builds a bridge of floating stones to the island. Vibhishana defects;
   Kumbhakarna, woken from his long sleep, fights and falls. Rama kills Ravana; Vibhishana is crowned among the ruins.
   **→ Chapter II, Fire (storm) and Chapter III, Ash (moonrise)**
6. **Uttara Kanda.** The return to Ayodhya. (Outside this scroll.)

| Cole | The Fall of Lanka | Film mood | Sound |
|---|---|---|---|
| The Consummation of Empire | **Golden Lanka**: the gold city at noon; Ravana in procession; Sita in the Ashoka grove | noon, gold, calm | court |
| Destruction | **The War**: the bridge of stones, the army at the walls, fire; Kumbhakarna falling | storm, fire, smoke | war |
| Desolation | **Ashes**: the burnt city by moonrise; one Ashoka tree still flowering | mist, moon, stillness | night |

---

## Assets you must provide
Put every file at the same path under `public/`, replacing Cole's file of the same name, so the engine finds it
without code changes. Sizes and formats are measured on the current files. Match them exactly where marked **exact**.

### 1. The three paintings (make these first: everything else is made from them)
One artist or one style for all three, as Cole's series is: same viewpoint, same horizon and same landmark (e.g. the
mountain Trikuta behind Lanka) in all three, so the city is recognisably the same place in each. They can be
commissioned, painted by you, or public-domain works (Mewar Ramayana, 1649–53, British Library; Pahari *Siege of
Lanka* series, Guler, c. 1725; Raja Ravi Varma, 1848–1906). If they are historical folios, the films below still have
to be made 16:9.

| File | Size | What it is |
|---|---|---|
| `assets/paintings/consummation.webp` | 2000 px wide, any aspect (Cole: 2000×1356) | **Golden Lanka**, the original, shown in the overlay |
| `assets/paintings/destruction.webp` | 2000 px wide (Cole: 2000×1240) | **The War**, the original |
| `assets/paintings/desolation.webp` | 2000 px wide (Cole: 2000×1244) | **Ashes**, the original |
| `assets/paintings/*-thumb.webp` (×3) | 480 px wide, same aspect as its painting | card and rail thumbnails |

Keep the file names (the engine and markup point at them); only the pictures change.

### 2. The two paintings that hang in the hall
| File | Size | What it is |
|---|---|---|
| `assets/hall/painting.webp` | **exact 2688×1520** | *Golden Lanka* as it hangs in the frame (16:9 crop). The film's chapter I starts from this exact picture |
| `assets/hall/painting-desolation.webp` | **exact 2688×1520** | *Ashes* as it hangs in the ruined hall. Chapter III ends on this exact picture |

### 3. The films (the heart of it)
Three chapters, each as a packed WebP frame sequence in two resolutions.

| File | Frames @ 24 fps (Cole) | Resolution | Size (Cole) |
|---|---|---|---|
| `assets/film/ch1-3d-hd.bin` | 352 (14.7 s) | **exact 1920×1080** | 18.1 MB |
| `assets/film/ch2-3d-hd.bin` | 291 (12.1 s) | **exact 1920×1080** | 17.8 MB |
| `assets/film/ch3-3d-hd.bin` | 241 (10.0 s) | **exact 1920×1080** | 12.7 MB |
| `assets/film/ch1-3d-720.bin` | same frames | **exact 1280×720** | 9.8 MB |
| `assets/film/ch2-3d-720.bin` | same frames | **exact 1280×720** | 9.5 MB |
| `assets/film/ch3-3d-720.bin` | same frames | **exact 1280×720** | 6.5 MB |

Frame counts may differ from Cole's (aim for 10–15 s per chapter), but the `-hd` and `-720` of a chapter must have
the same number of frames, and every file must stay under 25 MiB.

**How each film must move**, so the engine's dive, joins and pull-out land seamlessly:

- **Chapter I** starts as the hall painting itself: frame 0 is `hall/painting.webp` filling the frame (scale ≈ 1, no
  offset), then the camera pushes **steadily and smoothly in** (an accelerating dolly towards one point of the
  painting, no cuts, no pans) for the first ~2 s, and only then does the world start to move: flags, water, the
  procession. The point it pushes towards should sit near the bottom middle of the painting (Cole's: 48% from the
  left, at the bottom edge). Past ~2 s it is free: travel through the city, find Ravana's procession (keep him right
  of centre around frames 120–196, the phone layout slides there), end looking out over the sea.
- **Chapter II** starts on chapter I's last frame (same picture) and **eases in** from near-stillness; the light turns
  to storm. The bridge of stones, the army at the walls, fire. Kumbhakarna falling, right of centre around frames
  108–224. The last ~1.5 s slows into the join; chapter III picks up from its last frame.
- **Chapter III** starts on chapter II's last frame: smoke, then mist and moonrise over the burnt city; the Ashoka
  tree left of centre around frames 118–240. It **ends by pulling back** until the frame is exactly
  `hall/painting-desolation.webp` (scale ≈ 1), still easing backwards on the last frame.
- Steady camera throughout: no handheld shake, no cuts, no fades to black, no text, no letterboxing. 16:9 full frame.

**Packing.** Each `.bin` is: a little-endian uint32 frame count `n`, then `n + 1` little-endian uint32 byte offsets
(from the start of the file; the last one is the file length), then the WebP frames one after another. Export the
frames as PNG, encode each to WebP (lossy, ~50 KB per 1080p frame and ~28 KB per 720p frame, e.g.
`cwebp -q 72`), then pack them in order:

```js
// pack.mjs: node pack.mjs out.bin frame0001.webp frame0002.webp …
import fs from 'node:fs';
const [out, ...files] = process.argv.slice(2);
const frames = files.map((f) => fs.readFileSync(f));
const head = Buffer.alloc(4 * (frames.length + 2));
head.writeUInt32LE(frames.length, 0);
let at = head.length;
frames.forEach((f, i) => { head.writeUInt32LE(at, 4 * (i + 1)); at += f.length; });
head.writeUInt32LE(at, 4 * (frames.length + 1));
fs.writeFileSync(out, Buffer.concat([head, ...frames]));
```

### 4. Sound
| File | Format | Mood |
|---|---|---|
| `assets/audio/noon.m4a` | AAC, 44.1 kHz stereo, 128 kb/s, ~51 s, **seamless loop** | **Court**: sea against the walls, distant temple bells, a soft veena, crowd far off |
| `assets/audio/storm.m4a` | same | **War**: wind and rain, war drums, conch shells, fire crackling, an army far off |
| `assets/audio/night.m4a` | same | **Night**: a low tanpura drone, crickets, slow sea; also plays in the hall at rest |

Keep each under ~850 KB. No speech, no melody that ends: they are cross-faded and looped.

### 5. Share image and stills
| File | Size | What it is |
|---|---|---|
| `assets/og.jpg` | **exact 1200×630** JPEG, ~130 KB | the share card: Golden Lanka with "The Fall of Lanka" |
| `assets/frames/01–13.webp` | 1920×1086 | optional key stills of the film; no page loads them |

### 6. Kept as they are
The hall's materials (`hall/floor`, `marble`, `plaster`, `frame`, `frame-normal`, `frame-arm`, `bust`,
`bust-normal`, `bust.bin`), the fonts and their licences, `ui/cursor-cross.svg` and `js/vendor/three.*`. These are
the hall itself, not Cole's story. `hall/plate*.webp` are used only with `?hall=photo` and can be left alone.

---

## The copy

### `index.html`
- `<title>` and `og:title`: `The Fall of Lanka — Valmiki's Ramayana`
- `description` and `og:description`: `Three paintings. One golden city. Its whole life in a single scroll.`

### `src/App.tsx` (strings only, keep every id, class and attribute)
| Element | Was | Becomes |
|---|---|---|
| `.preloader__top` | Thomas Cole, 1833–1836 | Valmiki, the Ramayana |
| `.preloader__title`, `#logo` | The Course<br />of Empire | The Fall<br />of Lanka |
| `#logo` `aria-label` | The Course of Empire — back to start | The Fall of Lanka — back to start |
| `#cardCap` | III/V, The Consummation, 1836 | I/III, Golden Lanka |
| rail 0 `.rail__meta` / `.rail__name` | III/V — Noon / 1836<br />The Consummation | I/III — Gold / Sundara Kanda<br />Golden Lanka |
| rail 1 | IV/V — Storm / 1836<br />Destruction | II/III — Fire / Yuddha Kanda<br />The War |
| rail 2 | V/V — Moonrise / 1836<br />Desolation | III/III — Ash / Yuddha Kanda<br />Ashes |
| `#ovNote` | This is the original canvas. … | This is the original painting. The journey you scrolled through is an interpretation of it. |

### `public/js/content3d.js`
Replace the file with this. The timings are Cole's: they line up with structure (title, moment, centre line) and
must be re-timed to the new films (each `at('chN', s)` is seconds of film into that chapter, so read the second off
the frame where the subject appears and divide the frame number by 24). Fill the bracketed overlay fields from the
chosen paintings.

```js
/* The Fall of Lanka, 3D version — texts and their places on the timeline.
   Everything a non-developer may want to edit lives in this file.

   `at(id, sec)` is a moment: `sec` seconds into the part called `id`. The parts are
   hero · in (the flight to the frame) · ch1 · ch2 · ch3 · out (back into the hall, now in ruins) · finale · return.
   Seconds are seconds of film, so a text that starts at at('ch2', 5.9) appears on the frame 5.9 s into chapter II. */
export function buildContent(at, end) {
  /* ---- Chapters (card, rail, overlay) ---- */
  const CHAPTERS = [
    {
      start: at('ch1', 0.35), end: at('ch2'),
      cardCaption: 'I/III, Golden Lanka',
      thumb: 'assets/paintings/consummation-thumb.webp',
      overlay: {
        year: '[year]',
        title: 'Golden Lanka',
        label: ['[medium]', '[size]', '[collection]'],
        image: 'assets/paintings/consummation.webp',
        alt: 'Golden Lanka: an island city of gold palaces around a harbour at noon.',
        text: [
          'Hanuman crosses the ocean in a single leap and finds Lanka shining at noon: palaces of gold, gardens, a city at the height of its power. In the Ashoka grove Sita sits under guard, and gives Ravana the same answer every day.',
          '[About the painting: its artist, when and for whom it was made.]',
        ],
      },
    },
    {
      start: at('ch2'), end: at('ch3'),
      cardCaption: 'II/III, The War',
      thumb: 'assets/paintings/destruction-thumb.webp',
      overlay: {
        year: '[year]',
        title: 'The War for Lanka',
        label: ['[medium]', '[size]', '[collection]'],
        image: 'assets/paintings/destruction.webp',
        alt: 'The War for Lanka: the same city burning, an army at its walls.',
        text: [
          'Rama’s army of monkeys and bears crosses on a bridge built stone by stone across the sea. For days the battle turns back and forth before the walls, and Lanka’s generals fall one by one.',
          '[About the painting.]',
        ],
      },
    },
    {
      start: at('ch3'), end: at('out'),
      cardCaption: 'III/III, Ashes',
      thumb: 'assets/paintings/desolation-thumb.webp',
      overlay: {
        year: '[year]',
        title: 'Ashes',
        label: ['[medium]', '[size]', '[collection]'],
        image: 'assets/paintings/desolation.webp',
        alt: 'Ashes: the burnt city under a rising moon, one flowering tree.',
        text: [
          'Ravana is killed by Rama’s arrow. Vibhishana, who warned him and was driven out, is crowned in his place. The city survives. Its king’s certainty does not.',
          '[About the painting.]',
        ],
      },
    },
  ];

  /* Card is hidden while the camera is between paintings. */
  const CARD_RANGES = [
    [at('ch1', 1.3), at('ch1', 11.8)],
    [at('ch2', 1.3), at('ch2', 8.9)],
    [at('ch3', 5.6), at('ch3', 9.6)],
  ];

  /* Rail is visible from the first painting to the way out. */
  const RAIL_RANGE = [at('ch1', 0.35), at('out', 0.4)];

  /* ---- Scenes (texts over the film) ----
     type 'title'  : small label + big title bottom left, paragraph on the right
     type 'center' : one line in the middle of the screen
     width         : paragraph width in design pixels (1440 grid)
     phoneWidth    : its width on a phone (390 grid)
     <br class="wide"> in a title breaks the line on a computer only */
  const SCENES = [
    {
      id: 'hero', type: 'title', ranges: [[0, at('in', 1.6)], [at('return', 4.84), end + 1]],
      label: 'Valmiki, the Ramayana', title: 'The Fall<br>of Lanka',
      body: 'Three paintings. One golden city. Its whole life in a single scroll.', width: 244, phoneWidth: 220,
    },
    {
      id: 'ch1', type: 'title', range: [at('ch1', 1.3), at('ch1', 3.8)],
      label: 'Valmiki, Sundara Kanda', title: 'Golden<br>Lanka',
      body: 'An island of gold, built by the architect of the gods. Its king has conquered heaven, and believes nothing can reach him.', width: 244, phoneWidth: 308,
    },
    {
      id: 'conqueror', type: 'title', range: [at('ch1', 4.9), at('ch1', 7.3)],
      label: 'Valmiki, Sundara Kanda', title: 'The ten-headed king',
      body: 'Ravana rides through his city in triumph. In a grove beyond the walls, the queen he stole will not look at him.', width: 244, phoneWidth: 308,
    },
    { id: 'sky', type: 'center', range: [at('ch1', 12.5), at('ch2', 0.5)], text: 'Then the sea is bridged.', phoneWidth: 308 },
    {
      id: 'ch2', type: 'title', range: [at('ch2', 1.3), at('ch2', 4.3)],
      label: 'Valmiki, Yuddha Kanda', title: 'The War',
      body: 'A bridge of floating stones carries an army of the forest across the sea. The golden walls are breached, and the city burns.', width: 244, phoneWidth: 335,
    },
    {
      id: 'statue', type: 'title', range: [at('ch2', 5.9), at('ch2', 8.9)],
      label: 'Valmiki, Yuddha Kanda', title: 'The giant<br>who warned',
      body: 'Kumbhakarna, woken from his long sleep, falls defending his brother’s war. He had told Ravana to give her back.', width: 244, phoneWidth: 308,
    },
    { id: 'water', type: 'center', range: [at('ch2', 9.9), at('ch3', 3.4)], text: 'And then the ten heads fall silent.', phoneWidth: 162 },
    {
      id: 'ch3', type: 'title', range: [at('ch3', 5.6), at('ch3', 7.3)],
      label: 'Valmiki, Yuddha Kanda', title: 'Ashes',
      body: 'The king is dead. The brother who left him is crowned among the ruins. The gold is still here.', width: 244, phoneWidth: 320,
    },
    {
      id: 'column', type: 'title', range: [at('ch3', 7.6), at('ch3', 9.6)],
      label: 'Valmiki, Yuddha Kanda', title: 'The Ashoka tree',
      body: 'In the empty grove one tree still flowers. It is the only thing in Lanka that never surrendered.', width: 244, phoneWidth: 308,
    },
    {
      id: 'finale', type: 'title', range: [at('out', 3.9), at('return', 0.55)],
      label: 'Valmiki, the Ramayana', title: 'Every king believes <br class="wide">he is the exception.',
      body: 'Ravana knew every scripture and ruled three worlds. He lost all of it for the one thing he could not have.', width: 244, phoneWidth: 320,
      bodyRange: [at('out', 3.9), at('finale', 3.1)],
    },
  ];

  const AGAIN_RANGE = [at('finale', 3.1), at('return', 0.55)];
  const AGAIN_MS = 5200;
  const HINT_AGAIN_RANGE = [at('out', 3.9), at('return', 4.84)];
  const TOUCH_RANGES = [[0, at('in', 1.2)], [at('out', 4.2), at('return', 0.9)], [at('return', 4.84), end + 1]];

  return { CHAPTERS, CARD_RANGES, RAIL_RANGE, SCENES, AGAIN_RANGE, AGAIN_MS, HINT_AGAIN_RANGE, TOUCH_RANGES };
}
```

The scene `id`s (`conqueror`, `sky`, `statue`, `water`, `column`) are internal names: keep them.

---

## Re-measure on the new films
Cole's films were measured by hand, so these values in `public/js/hero3d.js` are tied to his frames. Change only
these, with the films in place:

| Constant (line) | What it is | How to set it |
|---|---|---|
| `FILM_AT_PORTAL` (42) | chapter I frame where the dive hands over to the film (Cole: 44, ~1.8 s in) | the last frame of the pure push-in, before anything in the scene moves |
| `FILM_ORIGIN` (43) | frame chapter I's text and sound seconds count from (Cole: 20) | keep at ~`FILM_AT_PORTAL − 24` |
| `CH1_END`, `CH2_END` (44) | last frame of chapters I and II | frame count − 1 |
| `CH3_EXIT` (45) | last frame of chapter III | frame count − 1 |
| `FILM_IN_PAINTING` (103) | for frames 0, 4, 8 … `FILM_AT_PORTAL`: `[frame, scale, left, top, width, height]` of the painting each frame shows, as shares of the painting | align each early frame with `hall/painting.webp` (OpenCV `findTransformECC` with `MOTION_AFFINE`, or ORB features + `estimateAffinePartial2D`), then smooth the curve |
| `DIVE.by`, `DIVE.focus`, `DIVE.push` (61–63) | scale at `FILM_AT_PORTAL`; the fixed point of the push (0…1 from left, 0…1 from bottom); the log growth per frame there | `by` = the table's scale at `FILM_AT_PORTAL`; `focus` = the zoom's fixed point; `push` = ln(scale[n+1]/scale[n]) at that frame |
| `pushIn`, `pushRate` (68–69) | chapter I's push as a quadratic in frame `p` | fit `ln(scale) = a·p + b·p²` over the push-in; `pushRate = a + 2b·p` |
| `uHole` (261) | centre of the region the first shown frame covers (from left, from bottom) and 1 / its width, 1 / its height | from the table row at `FILM_AT_PORTAL` |
| `REG_IN`, `REG_OUT` (73–74) | painting = s × film + t, in 854×480 units, at the way in (ch1 frame 0) and the way out (ch3 last frame) | align ch1 frame 0 with `painting.webp` and ch3's last frame with `painting-desolation.webp`, both scaled to 854×480 |
| `PULL_OUT` (70) | how fast chapter III is still pulling back on its last frame, per second | ln(scale) change over the last 24 frames |
| `RATE` (78–81) | speeds the film through the slow-downs at the joins | set the frame ranges to where your joins ease (Cole: ch2 254–290, ch3 0–16) |
| `FOCUS` (84–88) | on upright screens, where the picture slides to the subject: `[frame, share of the width brought to centre]` | the frames and x-positions of Ravana, Kumbhakarna and the Ashoka tree |
| `SOUND_TRACKS` (1522–1526) | the cross-fade points | keep the shape; move the `at('chN', s)` points to the new chapter lengths |

The easiest way to get clean numbers is to **render chapter I's first ~2 s yourself** from `hall/painting.webp`
(a pure zoom about one point at a chosen rate), then hand over to the generated motion. That makes `REG_IN` close to
the identity and gives `FILM_IN_PAINTING` exactly, because you chose the zoom. Do the same for chapter III's last
seconds (a pure zoom out onto `painting-desolation.webp`).

---

## Build order
1. **Paintings.** The three originals, the two hall crops (2688×1520) and the thumbnails.
2. **Films.** Chapter I from the hall painting, II continuing from I, III ending on the ruined-hall painting. Encode,
   pack, and check frame counts match between `-hd` and `-720`.
3. **Sound, share image.**
4. **Copy.** `content3d.js`, `App.tsx`, `index.html` as above.
5. **Measure.** The constants in the table, then re-time the texts and sound to the frames.
6. **Check** against *Done when*.

## Done when
- `npm run build` and `npm run lint` pass (the two `?v=` stylesheet notes are expected). Raise the `?v=` numbers on
  every changed file (`hero3d.js?v=` in `src/main.tsx`, `content3d.js?v=` in `hero3d.js`).
- `/?q=0`: the preloader reads "Valmiki, the Ramayana" / "The Fall of Lanka", counts to 100, its frame becomes Enter;
  the hall opens on *Golden Lanka* with no console errors and no request outside your own origin.
- `__hero3d.SEGS.map(s => s.id)` is still `hero, in, ch1, ch2, ch3, out, finale, return`.
- `__hero3d.pose(4.3, 20)` holds mid-flight with *Golden Lanka* large in its frame.
- **The dive never cuts.** Scrub slowly through the end of `in` into `ch1`: the painting grows into the film with no
  jump, wobble or change of colour at the hand-over, and the ragged opening with its line of light spreads from the
  middle.
- Scrolling on: "Golden Lanka" and "The ten-headed king" appear as Ravana is on screen; "Then the sea is bridged.";
  the war, "The War", "The giant who warned" as Kumbhakarna falls; "And then the ten heads fall silent."; "Ashes",
  "The Ashoka tree" over the tree; the chapter joins never stall or jump.
- **The way out never cuts:** the last frame of chapter III settles onto `painting-desolation.webp` in its frame, the
  hall around it is in ruins, "Every king believes he is the exception." then "Watch again"; scrolling on rebuilds the
  hall and the page returns to the top unseen.
- The card and the rail open the overlay with the right painting and text; Esc closes it. Sound toggles everywhere.
- At 390 × 844 (touch) the phone layout loads the `-720.bin` films and slides to Ravana, Kumbhakarna and the tree;
  at 768 × 1024 the tablet layout; nothing scrolls sideways at any size.
- Without WebGL 2 the note "This page needs WebGL 2." covers the page.
