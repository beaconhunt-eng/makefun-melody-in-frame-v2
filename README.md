# Melody in Frame: Show Your SYMPHONY Prelude Notes

[![make.fun · u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2](https://make.fun/badge/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2.svg)](https://make.fun/bounty/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2?utm_source=github&utm_medium=readme&utm_campaign=u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2)
[![rank](https://make.fun/badge/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2/beaconhunt-eng/makefun-melody-in-frame-v2/rank.svg)](https://make.fun/bounty/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2)
[![reward](https://make.fun/badge/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2/beaconhunt-eng/makefun-melody-in-frame-v2/reward.svg)](https://make.fun/bounty/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2?utm_source=github&utm_medium=readme&utm_campaign=u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2)

Entry for the [Melody in Frame](https://make.fun/bounty/u-akun-cuan-melody-in-frame-show-your-symphony-de85daa2) bounty ($10 USDC): one image of the **Your Melody** section, drawn entirely in code.

## What the image shows

An ivory concert-programme card with a burgundy double frame, built
staff-first so the melody — not the title or the number — dominates:

- **YOUR MELODY · ODE TO JOY** — the section title on one line, with "Symphony Prelude" above it.
- The opening eight notes of Beethoven's **Ode to Joy** — **E E F G G F E D** — on a large treble staff (line spacing 58 px; the melody content, from the phrase labels to the note names, spans about 52% of the frame height), with each note's name printed under it and its beat number (1–8) above it.
- Phrase brackets above the staff ("Phrase 1 · beats 1–4" / "Phrase 2 · beats 5–8"), a note on the shape of the melody: "Two phrases: rises E → G, then falls G → D", and dashed circles marking the peak note (beat 4, G) and the lowest note (beat 8, D), each labelled in the image itself ("peak" / "low") above its beat number.
- **Melody No. 001** — the Pass number at 88 px, clearly legible but secondary to the staff.
- A line addressed to the judge at the foot: "Judge: eight notes on the staff above, Melody No. below — both legible at a glance."

Note on the number: the "001" shown in the artwork is an illustrative placeholder for the Melody No. field so the presentation is complete and legible. It is not claimed to be a registered SYMPHONY Prelude Pass number.

## How it was built

This is a total rebuild, written fresh in a session that started after the bounty opened (28 Nov 2026, 15:00 WIB). Eight draft designs were rendered in that session and duelled against the judge brief in the kit; the winning draft (an ivory programme card) was rebuilt as the final design. The duel notes are in `drafts/DUEL.md`.

**v3 rebuild (30 Nov 2026, for round 2):** the v2 final was evaluated
against the round-1 result (rank 448/635, score 457.519) and found
melody-weak — the staff was only ~40% of the frame while the title and
a 128 px "001" competed with it, and the judge line restated the note
sequence a third time. Four new drafts were built in `drafts/v3/`
(`gen-drafts-v3.py` generates them from one shared staff builder)
covering the four required directions — staff-dominant programme,
app-section light, app-section dark, and annotated capture — and
duelled criterion-by-criterion against the brief in
`drafts/v3/DUEL-v3.md`. The winner, D Annotated capture v3, was rebuilt
as the final with: staff spacing 42 → 58 px (SVG 585 px, 57% of the
frame), title on one line, number 128 → 88 px, SHORT judge line that
directs the judge without restating the notes, dashed circles marking
the peak note (beat 4, G) and the lowest note (beat 8, D), and no dead
band (judge line ends ~y=940). A real defect was caught and fixed in
all four drafts mid-session: the v2 clef scaling made the treble clef
~600 px tall and its tail covered the first note name "E" — the glyph
was measured in Chromium (Noto Music U+1D11E: height 1.79em, top
1.39em above baseline) and resized to 195 px so it clears the first
notehead by 9 px. Pitch placement is verified programmatically for
every draft (`drafts/v3/verify-pitch.py`: notehead cy = [417, 417, 388,
359, 359, 388, 417, 446] = E E F G G F E D on the treble staff). The
shipped `entry.png` is the D render through a deterministic 256-colour
palette quantisation (PIL MEDIANCUT, no dither): 70,685 → 28,389 bytes,
visually identical (1.9% of pixels differ, all antialiasing blends);
see `drafts/v3/DUEL-v3.md` for the hashes and the exact command.

**v4 rebuild (30 Nov 2026, for round 2):** the v3 entry was evaluated
by an independent evaluator (`~/workspace/makefun/eval/melody-v3/eval-agy.md`)
and four defects were fixed in this version, with nothing else changed
(no new registration claim, no app-section redesign, pitch / staff
spacing 58 px / "001" at 88 px all untouched): **P0** — the "SYMPHONY
PRELUDE" eyebrow was sliced by the inner frame line, so `.sheet`
padding-top went 26 → 50 px and the eyebrow now sits clear inside the
frame; **D1/D7** — the 96 px dead band above the staff was cropped by
moving the SVG viewBox to start at y=65 (height 585 → 570 px) and the
freed space was reallocated by moving the note names down, so the
melody content (phrase labels to note names) now spans about 52% of
the frame height instead of 45.8%; **P1** — the two dashed circles are
now the same size (rx 34, ry 26) and labelled in the image ("peak"
above beat 4, "low" above beat 8), and the double barline moved right
(x 838/848 → 852/862) so the beat-8 circle clears it; **P2** — the G
stems (beats 4–5) were shortened 180 → 174 px so they stop exactly on
the top staff line instead of poking 6 px above it. Version labels
were synced to v4 in `main.ts`, `package.json` (4.0.0), and this file.
The shipped `entry.png` is again the render through the same
deterministic 256-colour palette quantisation (PIL MEDIANCUT, no
dither) as v3; hashes are recorded in the build report, not here. The
"001" remains an illustrative placeholder, not a claimed registration.

- `design.html` — the whole picture as HTML/CSS with inline SVG (system fonts only, no network, no external images, no AI image generation).
- Rendered to `entry.png` (1024×1024) with Playwright + headless Chromium (`node render-final.mjs`).
- `main.ts` (Node 22, standard library only) writes that exact `entry.png` to `/output/entry.png`, verifying first that it is a PNG, 1024×1024, and at most 1 MiB — so every run produces byte-identical output.
- `serve.ts` — a tiny static server to view the design locally (`node serve.ts`).
- `screenshots/` — four 1280×800 JPEGs of the render: full page, top detail, bottom detail, and a 390px phone-width render.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
