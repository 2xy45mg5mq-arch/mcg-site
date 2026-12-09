# Kan Vatan deck: change log

## 2026-12-09: v17 (mostly phone)

- Phone: small arrows replace the Back/Next pills; tap the left third of the screen to go back and anywhere else to go forward. Larger cast cards. The picture starts below the notch. "Operation Timber Sycamore" gets its own line.
- Desktop: "Operation Timber Sycamore" never splits across lines. Next and → never skip words. While a page still has lines to come, they reveal the next one (the video jumps to where that line's move begins). Once all lines are up, they turn the page. The desktop clips carry a keyframe at each line so the jump is instant.
- /kanvatan (`kanvatan.html`, same deploy): the page's own ✕ is hidden while the deck overlay is open, so only the deck's ✕ shows. The overlay closes from the deck's ✕ and "More on Kan Vatan" (`{kv:'close'}`), Escape on desktop, or browser back.

## 2026-12-09: v16 deployed (`index.html` and `m.html` only)

- Exit ✕ in the top-right corner on every page (`id="exit"`): goes to https://coyne-green.com/kanvatan, or posts `{kv:'close'}` when embedded. Phone Back and Next are 46px tall. Phone lines come in earlier. The desktop progress bar works from the keyboard.

## 2026-12-09: v15 deployed

- Red circles on "foreign wolves". The family's faces appear on the tree and dissolve into it before the title. No black dip or crack sound before the title. No "Explore the pilot" button. The camera moves through Abe's Syria pages. End page reads "Request the pilot", and "More on Kan Vatan" links to https://coyne-green.com/kanvatan. Includes the Web Audio music.

## 2026-12-08: upright phone build (current)

- `index.html`: widescreen deck for laptops and sideways phones. Upright phones are sent to `m.html`.
- `m.html`: upright phone version, one re-rendered clip per line (`b/`), sound through Web Audio with a phone mix (`build_m.mp3`, `climax_m.mp3`, per-line effects), cover still `cover_v.jpg`.
- Link preview: `og.jpg`.

### Fixes made after delivery (fold these into the next build, or a fresh copy will undo them)
- 2026-12-09, `m.html` (after v17): "Tap to begin" is `<span id="start" role="button" tabindex="0">`; before the deck starts only Enter or Space start it (previously any key did, so Tab started the deck). The stage behind the cover has `inert` until the deck starts, then the cover gets `inert` and focus moves to the first visible control (the ✕). Back/Next arrows sit `max(16px, env(safe-area-inset-*))` from the sides (were 6px); they stay 48×48.
- `m.html`: picture anchored to the top of the screen (on shorter phones the cast cards were cropped off or sat under the progress bars); "HATAY PROVINCE" and "SETTING UP THE SERIES" no longer split.
- `index.html`: music levels go through Web Audio (on iPhone both tracks played at once from the climax on); sideways phones get a slimmer control bar, a larger picture, and "Explore the pilot" in the corner instead of over the credit.
- 2026-12-09, `index.html` and `m.html`: end page has a "More on Kan Vatan" link (`id="more"`, `class="more"`; `m.html` already uses `id="back"` for its Back button). It closes the overlay when embedded on /kanvatan (posts `{kv:'close'}` to the parent), otherwise goes to /kanvatan. Escape closes the overlay when embedded (`index.html`). Both end-page pills have a tap target of at least 44px; in `m.html` they stack and the "Created by" credit moves up on short phones. Fold into the next build.

### Open
- Not checked on a physical phone; tested in Chrome emulating phone sizes.
- Baked into the upright clips, so they need a re-render: on the Syria pages "YILMAZ GROVE" and "BRANDO'S COMPOUND" run off the left edge; the large "TÜRKİYE" lettering sits behind the cast cards on some pages.
- On very tall full-screen phones the sides of the picture are cropped (for example "INCIRLIK" and the CIA tag).
- Story text on sideways phones is still small.
- Turning the phone mid-story restarts at the cover.
- `m.html` includes Android vibration and swipe up/down page turns.

### Unused files
`v/`, `m/` (the folder, not `m.html`), `w/` and `cover-up.jpg` belong to an earlier attempt the same day. Nothing loads them. They can be deleted. That attempt is kept on the git branch `kvintro-phone`.

## Updating the deck
Copy a new delivery over this folder and keep this file. See the repo's CLAUDE.md.
