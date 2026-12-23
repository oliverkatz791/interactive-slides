# How it works

Everything is in [`index.html`](../index.html): no build step, and nothing loaded from elsewhere but three typefaces from Google Fonts.

## The slides

| Part | How it works |
| --- | --- |
| Front page | Starts as a plain white slide and comes apart into the rest of the deck |
| Particles | 30,000 with momentum, simulated on the graphics card (WebGL2 transform feedback). They become each slide's content. Phones, tablets, and computers with four processor cores or fewer get 16,000, and a slow device goes lower |
| "Live, not frozen" | Reads your device as you watch: frame time, pointer speed, and window size. Nothing leaves the page |
| "Let people turn the knobs" | Strange attractors (Lorenz, Aizawa, Thomas, Halvorsen, and Burke–Shaw), steered with sliders |
| "Not an animation" | A playground with seven pointer behaviours: four when you move, three when you press |
| "Change one line" | A theme editor with eight presets. It recolours every slide |
| "One file, every screen" | A layout that rearranges itself as you change the screen's width |
| "Text that stays text" | Text that stays sharp however far you zoom |

Without WebGL2, the slides show without the particles. For anyone who has asked their device for less motion, the page's animations and transitions are off.

## Keys

| Key | What it does |
| --- | --- |
| Left and right arrows | Previous and next slide |
| Down arrow, Page Down, or Space | Next slide |
| Up arrow or Page Up | Previous slide |
| Home and End | First and last slide |
| F | Full screen |
| M, on the playground | Next behaviour for when you move |
| Escape, in the theme editor | Gives the arrow keys back to the slides |

On a slide taller than the window, the up and down arrows scroll it instead.

## Touch

| Gesture | What it does |
| --- | --- |
| Swipe sideways | Previous or next slide |
| Drag any other way | Stirs the particles, as a mouse does |
| Tap | Sends a ring through the particles |
| Drag, hold, or tap on the playground | Does what the chosen press does: pulls out a tail, charges a burst, or sends a shockwave |

On a slide taller than the screen, a drag up or down scrolls it instead.

## Inside another page

Shown in a frame, such as a portfolio's viewer, the deck keeps its mark in the corner and leaves out its name, which the page around it already shows.

## Where it is published

[oliverkatz.me](https://oliverkatz.me) shows a copy of `index.html` from `main`, with its typefaces served from there instead of from Google.
