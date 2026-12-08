# Kan Vatan deck: change log

## 2026-12-08: upright phone build (current)

- `index.html`: widescreen deck for laptops and sideways phones. Upright phones are sent to `m.html`.
- `m.html`: upright phone version, one re-rendered clip per line (`b/`), sound through Web Audio with a phone mix (`build_m.mp3`, `climax_m.mp3`, per-line effects), cover still `cover_v.jpg`.
- Link preview: `og.jpg`.

### Unused files
`v/`, `m/` (the folder, not `m.html`), `w/` and `cover-up.jpg` belong to an earlier attempt the same day. Nothing loads them. They can be deleted. That attempt is kept on the git branch `kvintro-phone`.

## Updating the deck
Copy a new delivery over this folder and keep this file. See the repo's CLAUDE.md.
