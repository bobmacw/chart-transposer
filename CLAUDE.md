# Chart Transposer: house rules

Live at https://bobmacw.github.io/chart-transposer/ (GitHub Pages, deployed from `main`).
Used by Bob's band at rehearsal, so the live site must always work.

## Workflow: verification before anything goes live

- Never commit or push to `main`. `main` is protected; every change goes through a pull request.
- Work on a branch named for the change (e.g. `fix-tab-alignment`, `add-text-size`).
- Before opening the pull request, run the regression checks and add a new check for any bug being fixed.
- Preview the changed page so Bob can try it with a real chart before merging: in the Codespace, run `python3 -m http.server 8080` and open the forwarded port.
- The pull request description says, in plain words: what changed, why, how it was tested, and how to preview it.
- Bob merges. Merging is the approval. Never merge on his behalf.

## Code conventions

- One self-contained `index.html`: HTML, CSS and vanilla JavaScript inline. No frameworks, no build step, no external scripts except the GoatCounter visit counter.
- Only external resource allowed: the Google Fonts stylesheet (the page must still work without it).
- Always output the complete file.
- Keep a semver version in an HTML comment at the top of `index.html`; bump it with each change (patch for fixes, minor for features).
- Nothing the user pastes may leave their browser: the page's own script makes no network requests. The only analytics is GoatCounter (`https://gc.zgo.at/count.js`, dashboard https://bobmacw.goatcounter.com), which counts page visits only; add no other analytics or trackers.
- Escape pasted text before inserting it into the page.

## Transposing rules

- Only chord lines and `[bracketed]` chords change. Lyric words are never altered; the only spacing change is turning tabs into spaces.
- A line is a chord line when every token is a chord or a known marker (`|`, `x2`, `N.C.`, `%`, etc.).
- Plain-text charts: expand tabs to 8-column stops before transposing, so chord and lyric lines stay aligned.
- Charts typed in Word (tabs + proportional font) only line up in Word. "Chart from: Word" (or Auto, when it fits better) lays each line out as Word would (tab stops every 0.5 in, character widths from metric-compatible fonts: Carlito=Calibri, Arimo=Arial, Tinos=Times, Caladea=Cambria), finds the letter under each chord, and rebuilds the line with spaces. Auto picks the font and size where the most chords land on word starts; ties go to the common Word defaults (Calibri 11 first). Aptos (Word's newest default) has no open metric clone yet.
- Charts lined up in Apple Notes (spaces + proportional font, any font) only line up in that font. The paste's formatted copy names the font when there is one; otherwise "Chart from: Notes" or Auto tries the likely fonts. The browser measures installed fonts; built-in widths are the fallback. Auto needs clear evidence before it treats a spaces-only chart as Notes, so fixed-width charts are left alone. The Original box shows the chart in the font it was lined up in.
- Save PDF is built in the page (Letter, Courier, one type size small enough for the longest line, never wraps, a chord line stays with its lyric). Copy for Notes respaces chords for the chart's own font and sends that font along.
- Keep each chord at its original column; if a longer chord would collide, add one space.
- Slash chords: transpose the chord and the bass note separately (`C/E` → `G/B`).
- Spelling: notes in the target key use that key's accidentals; borrowed chords keep the original's sharp/flat direction (`Fm/Ab` in C → `Cm/Eb` in G). A natural note the original key normally sharpens is a lowered note and is spelled flat (`C` in A → `Bb` in G).

## Regression checks (C → G unless noted)

Automated in `tests/regression.mjs`, run by GitHub Actions (`.github/workflows/checks.yml`) on every pull request. Run locally with `npm install --no-save jsdom@26 && node tests/regression.mjs`. A pull request is not ready until the check is green. When fixing a bug, add a check that would have caught it.


- `C/E` → `G/B`, `D/F#` → `A/C#`, `Am7/G` → `Em7/D`, `Fm/Ab` → `Cm/Eb`, `Bb` → `F`, `Cmaj7/E` → `Gmaj7/B`
- C → F: `D/F#` → `G/B`, `Ab` → `Db`, `E7` → `A7`
- A lyric line starting "Am I the one" is unchanged.
- A chart using tabs between chords keeps each chord over the same word.
- `[C]Words [Am]here` → `[G]Words [Em]here`
- A → G: `C` → `Bb`, `F` → `Eb`
- A chart lined up in Word (Calibri 11, tabs + spaces) keeps each chord on the same word.
- A chart lined up in Notes with spaces (standard font or Times, with or without soft line breaks) keeps each chord on its word; the fixed-width version of the same chart is unchanged.
- Never commit copyrighted lyrics as test data; write original lines.
