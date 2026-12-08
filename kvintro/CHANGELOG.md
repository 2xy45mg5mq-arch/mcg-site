# Kan Vatan deck: change log

## 2026-12-08: phone version and fixes

**New for phones held upright**
- Full-screen 9:16 version, served only to upright phones. Pages are re-framed for a tall screen, cast cards run across the top, one line of text at a time sits on a paper fade at the bottom.
- One short clip per line. Tap right (or anywhere past the left third) for the next line, tap the left third to go back. Lines also play on by themselves inside a page; the last line of a page waits for a tap.
- Title, heading, season and closing pages keep their lines stacked, with the same letter slam.
- Phone sound mix: tighter range, effects forward, music underneath. "Best with sound" on the cover.

**All versions**
- Music fades now run through Web Audio, so they work on iPhone.
- Widescreen clips re-encoded with a keyframe at every line start.
- First-frame still on every clip; the next clip is loaded ahead; clips are only fetched as needed.
- Sized to the visible screen (dvh) with safe-area padding.
- Link preview (tree, KAN VATAN, "A Turkish-American Dizi") and paper-coloured browser bars on upright phones.

**Sideways phones**
- Lighter 960x540 clips, slimmer control bar (bigger picture), "Explore the pilot" moved to the corner so it no longer covers the credit.
- Phones say "Tap to begin" instead of "Click to begin".

Laptop and tablet layout is unchanged (checked pixel for pixel against the previous page).

## Open
- Not yet checked on a physical iPhone. Testing was Chrome emulating phone, laptop and tablet sizes.
- The original render project for the clips was not available. The upright clips are re-framed from the finished 1280x720 clips, so they are enlarged up to about 1.5x and look a little softer than a native 9:16 render would. A few map labels sit close to or just past the screen edge.
- The laptop cover button sits slightly right of centre (it did before; left as approved).

## Updating the deck
Do not unzip a new delivery over this folder: that would drop the phone version. See the repo's CLAUDE.md.
