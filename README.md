# 月の兎 · The Rabbit in the Moon

A single-page piece: the moon for any night, shaded from its age, with the old Japanese names for the nights of the lunar month and a trace of the rabbit pounding mochi in the maria.

Open `index.html` in a browser. It has no build step and no dependencies. The fonts (Zen Old Mincho, Zen Kaku Gothic New) load from Google Fonts, with system fallbacks.

Published as a claude.ai artifact: https://claude.ai/artifact/SFswfGaEdRZWMPRErxrA6t. The artifact host adds its own doctype and meta tags, so remove the first four lines of `index.html` before you publish it there again.

Notes:

- Moon age uses the mean synodic month (29.530588853 days) from the new moon of 2000-01-06 18:14 UTC, so it can be off by about half a day.
- The texture is procedural (value noise, maria as noisy ellipses, random craters, Tycho/Copernicus/Kepler rays). The maria and named craters are placed by hand from the near side.
- Light theme: a daytime moon whose dark side is transparent. Dark theme: night sky with stars and faint earthshine.
- `screenshot-dark.png` is from the first draft, before the trace stroke fix.

Made by Claude on 2026-10-14, as an open brief from Lilly.
