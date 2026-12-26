# English Individual Oral — interactive slide deck

Eight interactive 16:9 slides (960 × 540 px): one Learner Profile and one IB Global Issue reflection for each of **Oedipus the King**, **The Penelopiad**, **Hedda Gabler** and **Persepolis**.

**Live:** https://amywang2010.github.io/english-io-deck/

## Open it

- **Online:** open the link above.
- **Local build:** `English/dist/index.html` must be served together with `dist/art/` and `dist/ref/` (for example `python -m http.server 4190 --directory dist`). The folder `dist/` is the whole site.
- **Development:** `cd English && npm install && npm run dev` → http://127.0.0.1:5179

## Controls

| Input | Action |
| --- | --- |
| `→` / `PageDown`, `←` / `PageUp` | Next / previous slide |
| `Home`, `End` | First / last slide |
| `M` | Contents map |
| `Esc` | Close the open sheet, letter, panel or ending |
| `A` / `D` | Walk left / right through the Hedda drawing room (slide 05) |
| Letters on the keyboard | Type VEIL, WAR, KEYS, WHO on slide 08 |
| `#s1` … `#s8` in the address | Jump to a slide |

Each slide is its own interaction:

| # | Work · task | What you do |
| --- | --- | --- |
| 01 | Oedipus the King · Learner Profile | Loopsii-style hub: the topic, four points with icons, my thought, and four painted tiles (Characters, Conflicts, Events, Symbols & motifs). Click a tile to open a sheet with a painting and its evidence. |
| 02 | Oedipus the King · IB Global Issue (Politics, Power and Justice) | A marble king and queen on a temple dais. Click the eight gold tablets around the king to add evidence to the case. At 8/8 the king falls, THEBES turns to EXILE, and the layer tabs (Themes, Conflicts, Insights, Questions) carry the written analysis. |
| 03 | The Penelopiad · Learner Profile | Walk Duckie the purple duck around the 3D island by clicking five stops (Penelope, Characters, Conflicts, Events, Symbols & motifs). The red pill `let the maids answer` brings the rats out of the well: the island darkens, Duckie flees, and the card becomes the maids' reply. |
| 04 | The Penelopiad · IB Global Issue (Culture, Identity and Community) | Four evidence cards. `let the maids answer` switches the background, title and every card to the maids' replies; press `send the maids back` to return to Penelope's version. |
| 05 | Hedda Gabler · Learner Profile | A 3D drawing room (Hammershøi paintings, sofa, desk, stove, cabinet). Walk with `A` / `D` or the walk buttons, then click a glowing marker or object: parchment sheets open for Characters, Conflicts, Events, Symbols & motifs, and the letter holds my thought. |
| 06 | Hedda Gabler · IB Global Issue (Culture, Identity and Community) | Four objects in the room (stove, manuscript, pistols, vine leaves) each open a section panel; tile all four and the room seals. `Reach for the pistol` opens the ending with Brack's last line and the takeaway. |
| 07 | Persepolis · Learner Profile | A 2 × 2 comic spread of historical photographs. Click a photo or the tab row (Characters, Conflicts, Events, Symbols & motifs, My thought) for the evidence sheet. |
| 08 | Persepolis · IB Global Issue (Politics, Power and Justice) | Type VEIL, WAR, KEYS or WHO (or use the on-screen keys). VEIL wraps the planet in dark cloth, WAR sends planes, smoke and fire into the sky, KEYS adds orbiting gold keys, and WHO brings the veiled girl on the planet into focus and opens her section. |

## What comes from each reference site

| Site | Used here |
| --- | --- |
| **Loopsii** (loopsii.com) | Saans typeface, colour tokens (#c4f041, #fa8e66, #f3bd77, #bce6fa, #aac2aa), the spinning 3D tile mosaic backdrop, rounded tiles, pill chips. Slide 01. |
| **Don't Look Up** (dontlookup.app) | Printed-paper palette, circular gold tokens and the topple interaction on slide 02. |
| **A Goose Tale** (agoosetale.com) | The island world on slide 03: `geese.glb` with its idle / walk / run clips (re-tinted purple as Duckie), `well.glb`, `oak.glb`, `tent.glb`, the well-and-rats scene for the maids' answer. |
| **Cybear World** (cybear.it/world), **Sofia Ossman** (sofiaossman.com), **Katia Smet** (katiasmet.com) | Antonio, Figtree, PP Editorial New, Mea Culpa and Satoshi typefaces, pastel storybook card and white label pills (slide 03); pink palette, italic display type and the toggle that rewrites every card (slide 04). |
| **Jean-Marc Le Doux** (jeanmarcledoux.com) | Parchment, envelope, letter and wax seal images, Cormorant Garamond and the brass-on-ink palette of the 3D drawing room on slide 05. |
| **Santioni Spirits** (santionispirits.com), **Hotel Santa Caterina** (hotelsantacaterina.it) | Charles Rosie, GT Era Text and Nikkei Ultra, split display type, outlined buttons and the dim room on slide 06; cream paper, emerald headings and gold rules on the evidence sheets. |
| **Two26 Studio** (two26.studio) | MD Nichrome and Neue Montreal, blush palette (#f9e2e1, #f76204), oversized type, black pill tags and hard-shadowed panels on slide 07. |
| **Lexi's World** (lexisworld.org) | Google Sans, sky palette (#8fd6f2, #36c1ea, #ff8a3d), word cards with on-screen keyboard tiles and the small planet that changes when each word is typed on slide 08. |

Fonts: `src/assets/fonts` (inlined into the build).

## 3D scenes and models

- `public/ref/zeus.glb`, `goddess.glb` — CC0 marble statues from mint.gg, used as Oedipus and Jocasta on slide 02.
- `public/ref/goose.glb`, `well.glb`, `oak.glb`, `tent.glb` — from agoosetale.com, used on slide 03 (the goose is meshopt-compressed and needs `MeshoptDecoder`); the rats that swarm out of the well are built in code.
- `public/ref/parchment.webp`, `envelope.webp`, `letter.webp`, `seal.webp` — from jeanmarcledoux.com, used on slide 05.
- Slides 01, 02, 03, 05 and 08 run Three.js scenes in `src/scenes/`: `s1Loopsii.js`, `s2LookUp.js`, `s3Island.js`, `s5House.js`, `s8Planet.js`.
- Slide 06 is a 2.5D room built from `public/art/hamm-back.jpg` and `hamm-letter.jpg` with DOM object buttons.

## Images

All pictures are real downloaded files in `public/art/`, credited in the Credits overlay:

- **Oedipus:** Ingres, *Oedipus and the Sphinx*; Moreau, *Oedipus and the Sphinx* (1864); Gagneraux, *The Blind Oedipus*; Jalabert, *The Plague of Thebes*; Eckersberg, *Oedipus and Antigone*; Collier, *Priestess of Delphi*; Athenian pelike (photo Zde, CC BY-SA 4.0).
- **Penelopiad:** Waterhouse, *Penelope and the Suitors*, *The Siren*, *Circe Offering the Cup*, *A Mermaid*, *Gather Ye Rosebuds While Ye May*; A Goose Tale share image.
- **Hedda:** Hammershøi, *Ida Reading a Letter*, *Interior with a Woman Seen from Behind*, *Interior with an Easel*, *Room with a Woman at the Piano*; Ivanowski's Nazimova poster.
- **Persepolis:** historical photographs from Wikimedia Commons — 1979 women's march, clashes, Ashura demonstration, mass demonstration, firing squad, Khorramshahr, children of the war, mother of a martyr, Tehran airport 1980.

Full list and licences are in the Credits overlay and in `English/src/App.jsx`.

## How it is built

- Vite 6 + React 18 + Three.js 0.188 + GSAP; `vite-plugin-singlefile` inlines JS, CSS and fonts into `dist/index.html` (about 2.1 MB). `public/art` and `public/ref` are copied next to it.
- `src/content.js` holds every piece of slide copy, the four teacher sections, "My thought" and "Takeaway"; icons are names from `src/lib/icons.jsx`.
- `src/slides/S1.jsx` … `S8.jsx` and `src/styles/s1.css` … `s8.css`; shared WebGL helper in `src/scenes/useThreeScene.js`.
- `src/lib/art.js` builds the asset URLs (`art/…`, `ref/…`) from JavaScript; CSS should not use absolute `/art/...` URLs because the site is served from a sub-path.
- `src/App.jsx` is the shell: stage fit, arrow keys, hash routing, contents map, credits, `window.__deck.go(n)` for testing.
- Unused earlier scene files (`s3Meadow.js`, `s4Petals.js`, `s5Room.js`, `s6Ink.js`, `s7Collage.js`) are kept in `src/scenes/` for reference and are not bundled.

## Rebuild and publish

```bash
cd English
npm run build                      # writes dist/
# publish: push the contents of dist/ (plus a .nojekyll file) to the GitHub Pages repo
```

Live copy: https://github.com/amywang2010/english-io-deck (branch `main`, GitHub Pages from the repository root).

## Sources

Texts checked against `source/oedipus-storr.html` and `source/hedda-gabler.html`. Quotations are short and used for school study. The Persepolis and Iran–Iraq war photographs are historical documents and do not illustrate the comic. Reference-site assets (statues, goose, island models, parchment, letter, envelope, seal) are used for school study and credited in the deck.
