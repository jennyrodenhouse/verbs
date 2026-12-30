# Verbs

A website where each verb is performed, not just read. Doing the verb shows the word, its definition, and its history, set as justified type that fills the whole frame.

## Prototype: seven gesture verbs

| Verb | What you do | What happens |
| --- | --- | --- |
| hover | move the mouse | the word, definition, origin and history fill the frame; words near the pointer go dark and heavy |
| click | click | hover disappears; the word, definition, origin and history appear. Each further click swaps in the computing sense and signifier |
| double-click | click twice quickly (or double tap) | the entry appears twice, one copy landing just after the other. Each further double-click swaps in the computing sense |
| scroll | scroll the wheel (or swipe up/down) | the full entry scrolls and loops forever |
| drag | press and drag (or swipe sideways) | words get pulled along the lines and wrap back to the start |
| pinch | two fingers moving together (touchscreen or trackpad) | the pinch entry shrinks and repeats, packing more copies into the frame |
| stretch | two fingers moving apart | the stretch entry grows until a few giant words fill the frame |

A single click waits about a quarter second to make sure it is not a double-click. Move the mouse away after clicking, scrolling or dragging to return to hover. Keys: Space/Enter clicks, Shift+Space/Enter double-clicks, arrows scroll and drag, `-` and `+` (or ctrl+wheel) pinch and stretch, Esc returns to hover.

## Versions

- `/` (root): the first build, one full-frame performing area.
- `/v2/`: split in two halves. Left, all 251 verbs from the sheet. Type in the top bar to filter the list (Enter picks the first match, Esc clears). Click a verb (or use the arrow keys) and the right side shows its definition and etymology. Gaps in the sheet show in gray. Interactions are paused in this version. Link to a verb with `#name`, e.g. `/v2/#hover`.
- `/v3/`: built from the Figma frame. Three picker columns read as a sentence (subject, verb, object); the bottom row is the selection. Scroll, drag or click to pick. The black band below shows the verb's era (its date in computing) and its definition and etymology. Each verb's subject and object words come from the sheet's `Subjects` and `Objects` columns (comma-separated lists). Verbs with empty cells use the placeholder words from the Figma frame, set at the top of the script.
- `/v4/`: v3 inverted. The black band with the site title and the definition and etymology is on top; the picker columns sit below it, with the selection on their top row under the black bar.
- `/v5/`: the gesture drawing. Every verb is set along one curve; drag to pan, scroll or pinch to zoom. Click a word to turn it red and open its definition and etymology in a red panel over the right half (a bottom sheet on phones).
- `/v6/`: v5 without the side panel, on a faint sky-blue ground. Clicking a verb turns it red and sets its definition and etymology in red on the canvas, right next to the word, at the same size and face as the verbs (Figtree). It picks the side (right, left, below, above or a corner) that covers the fewest other verbs, and a patch of background behind the text keeps it readable where it does cover some.
- `/v7/`: v6 with imagery. A verb can have a picture (`IMAGES` near the top of the script, files in `v7/img/`) that fills the whole site behind the drawing while the verb is picked. The definition and etymology sit on a soft, uneven oval with a feathered edge, and a smaller one sits under the picked word. Both take one of the lighter tones from the picture right behind the text, and update as you pan; verbs without a picture use pale blue. Tests: `boot` (Bichard, Munchausen plate, `/v7/#boot`) and `trash` (Rackham, Þórr and Skrýmir, `/v7/#trash`). Each picture has a small credit beside the Fit button.
- `/v8/`: v7 on the updated website text sheet (198 verbs). The drawing is patched to match: the 75 words the sheet dropped are gone, and the 19 new verbs (annotate, ban, checkout, dismiss, export, focus, import, install, label, launch, lint, log in/out, nudge, phish, purge, request, score, touch, track) are set in Figtree outlines in freed spots, at the angle of the word they replace, then everything was spread out to close the gaps. Words carry their verb in `data-w`. Pictures: boot, trash and annotate.
- `/v9/`: v8 with the updated drawing from the project tool: all 204 rows of the sheet set as single-line strokes in Schibsted Grotesk. The second copy of the six verbs the sheet lists twice (drag, grab, prompt, pull, swipe, tag) is dropped, leaving 198. Each stroke has a wider invisible copy under it so it's easy to click, and the entry text is set in Schibsted Grotesk to match.

## Files

- `index.html` page and styles
- `app.js` layout and interaction engine (fits justified text to the frame)
- `data/verbs.js` entries for the performable verbs, generated from the New Verbs spreadsheet
- `data/all-verbs.js` every verb in the sheet with its definition and etymology
- `v2/` the split version
- `v3/` the sentence version from the Figma design
- `v4/` v3 upside down: title and entry on top, pickers below
- `v5/` gesture drawing (`gesture.svg`, outlined words keyed by `data-i`) with pan, zoom and a red entry panel
- `v6/` v5 with the entry set on the canvas instead of a panel
- `v7/` v6 plus per-verb background images
- `v8/` v7 on the new sheet, with the drawing patched to its verb list
- `v9/` v8 with the updated single-line drawing
- `scripts/export_verbs.py` regenerates the data
- `data/website-text.js` the updated "website text" sheet (198 verbs, with imagery, sense, users, actors and stories); `scripts/export_website_text.py` regenerates it

## Updating the data

```
python3 scripts/export_verbs.py path/to/New-Verbs.xlsx hover click double-click scroll drag@2 pinch stretch
```

`drag@2` picks the second `drag` row (desktop, c.1984). Pass no verbs to export every row. Columns whose header starts with `Subjects` or `Objects` are read as comma-separated lists for v3.

Run locally with `python3 -m http.server` and open http://localhost:8000.
