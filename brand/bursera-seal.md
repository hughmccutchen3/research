# The Bursera Provenance Seal — reference

**Status:** standard component (BURSBUILD-S16, 2026-07-19); restyled to option B at BURSBUILD-S33 (2026-12-11, Hugh's ruling). Style-guide entry: SITE_DESIGN_PRINCIPLES.md §2.

**What it is:** the B mark plus a stacked HUMAN / LED label, placed in the top-right of every published piece's cover. It links to the piece's own rendered provenance block (`id="provenance"`). Hover shows "Full Provenance Below". A one-time ~3s saffron glow runs on page open (CSS only; respects prefers-reduced-motion). Implements the provenance-link half of the Being-Bursera Charter §5.3 seal; the /verify/<id> link is added when RES-449 builds.

## Canonical assets
- Mark: `favicon.svg` (repo root), also rendered as `favicon.ico` (16/32/48) and `apple-touch-icon.png` (180, square corners). Live at https://burseraconsulting.com/favicon.svg
- The B is an outline path taken from Archivo ExtraBold (800), centred with a cap height of 58 on the 100-unit box, so it renders identically with no font loaded.
- Styles: `.bseal*` rules + `@keyframes bglow` in `styles.css` (section 14). Live at https://burseraconsulting.com/styles.css
- Colours: saffron square #F2B632 · ink B #111111 · label white on dark or cobalt covers, ink #111111 on light covers (`bseal--light`).
- Replaced: the S16 navy #0F172A + gold #C9A33D mark with a Georgia B. Its colours are written into each piece's markup, so the S33 change was a scripted replace across every published piece and the build scripts that emit the seal (`build_p1.py`, `build_llm4md.py`, `internal/_build/aijm-site-assembler/assemble.py`; the graepel and wwvb builders copy it from their template page).

## Markup (copy verbatim)
Host container needs `bseal-host` class (or `position:relative`). Use `bseal--light` on light covers.

```html
<a class="bseal" href="#provenance" aria-label="Full provenance below"><svg class="bmark" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg" role="img" aria-hidden="true"><rect width="100" height="100" rx="10" fill="#F2B632"/><path fill="#111111" d="M23.5 79V21H58.9Q63.4 21 67.1 22.8Q70.7 24.5 72.8 27.8Q75 31 75 35.3Q75 39.1 73.7 41.8Q72.4 44.5 70.2 46.2Q68.1 47.8 65.4 48.7V49Q68.5 49.7 71 51.4Q73.6 53.2 75 56.1Q76.5 59.1 76.5 63.3Q76.5 68.3 74.1 71.8Q71.8 75.3 67.9 77.1Q64 79 59.2 79ZM38.6 67.3H55.1Q57.8 67.3 59.4 65.7Q61.1 64.1 61.1 60.8Q61.1 59.1 60.3 57.7Q59.6 56.3 58.2 55.5Q56.8 54.8 54.8 54.8H38.6ZM38.6 44H53.7Q55.6 44 56.9 43.3Q58.2 42.5 58.9 41.2Q59.6 39.8 59.6 38Q59.6 35.3 58 33.7Q56.4 32.2 54 32.2H38.6Z"/></svg><span class="btext"><span>Human</span><span>Led</span></span><span class="btip">Full Provenance Below</span></a>
```

The target document must contain a rendered provenance block carrying `id="provenance"`.

## Using it from another project
- On any page that links the site stylesheet: `<link rel="stylesheet" href="https://burseraconsulting.com/styles.css">` + the markup above.
- Standalone (no stylesheet): copy the `.bseal` CSS block from styles.css section 14 into the page's own styles.
- From a Cowork session: read `C:\github\research\brand\bursera-seal.md` (this file) and `C:\github\research\styles.css`.
