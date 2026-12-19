# Kill Team One-Pager — Build Plan

Primary source (since Dec 2026): the **official French team-rules PDFs** published by Games Workshop at
<https://www.warhammer-community.com/en-gb/downloads/kill-team/> (filter language = French, e.g.
`fre_28-10_kill_team_team_rules_nemesis_claw-….pdf`). Each PDF carries the datacards, faction rules,
ploys, equipment **and** a *Journal de Bord* listing the errata — the card text in the PDF is always the
current, authoritative wording.

Legacy source: `https://kt.wargamebuilder.com/fr/killteam/view/[ID]` — that site's database has been
down and its content lags the GW errata, so prefer the GW PDFs above.

---

## Non-negotiable constraints

**1. Fits on one A4 landscape page when printed.**
Every layout, font size, and spacing decision must serve this goal. If content overflows, reduce padding, font size, or restructure the layout — never remove gameplay-relevant content.

**1b. Minimum font size ≈ 4pt (5.3px) — small but readable. HARD CONSTRAINT.**
No printed text may be smaller than ~4pt (`5.3px` at 96dpi) — this includes body text, rule/ability/ploy/equipment descriptions, every summary tag, and labels/badges. Do **not** shrink type below this to make things fit. Reclaim space instead by tightening `line-height` (down to `1.0`), padding, margins and gaps, or restructuring. Constraints #1 (one page) and #1b (4pt floor) must **both** hold; if they seem to conflict, reclaim via spacing — never by going below 4pt.

**Conversely, when the page has spare room, spend it on readability** rather than leaving a big empty band at the bottom: raise `line-height` back up (toward ~`1.2`) and enlarge the glossary toward 4pt. Tune this per sheet — a 5-operative team has lots of slack; an 11-operative team has almost none.

**The only exception is the weapon-rules glossary (Règles des Armes):** because it is bulky reference text, it may drop below 4pt to save space. It must, however, stay large enough to print cleanly on a standard consumer printer — treat **~3pt (`4px`) as its hard floor**, and make it larger when the page has room.

**1c. Printer-safe margins — HARD CONSTRAINT.**
The page must keep a **minimum 10mm margin on all four sides.** Most consumer inkjet/laser printers have an unprintable border of ≤6mm, so 10mm guarantees content is never clipped on A4.

**Bake the margin into the content as padding — do NOT rely on `@page { margin }`.** Chrome's print/PDF engine frequently *ignores* `@page` margins (and the browser's own "Margins" dropdown can zero them), which prints the sheet edge-to-edge. Put the padding on **`body`**, not `.page` — the `<header>` and `<footer>` are siblings of `.page`, so padding on `.page` leaves them bleeding to the edges. `body` wraps all three:
```css
@page { size: landscape; margin: 0; }
@media print { body { padding: 10mm; } }   /* the 10mm padding IS the margin, on every side */
```
With `box-sizing: border-box`, the content area becomes ≈ 277 × 190 mm on A4 landscape. Do **not** shrink the padding below 10mm to win space — reclaim inside the content instead. Always confirm the margin by **measuring the rasterised PDF's borders on all four sides** (Step 7) — a page-count check alone will *not* catch a missing margin.

**Also — never put `opacity`/transparency on text (or on an element wrapping text).** Semi-transparent text is rasterised on PDF export and prints blurry; use a solid (muted) colour instead so glyphs stay crisp vector text. A quick test: after exporting to PDF, the text must be *selectable/extractable* — if it isn't, it was rasterised and will print fuzzy.

**2. Exact wording from the source.**
Every rule, ability, ploy, and equipment description must be copied verbatim from the official French team-rules PDF (warhammer-community.com). Do not paraphrase, summarise, or rewrite. Bold tags may be added on terms already emphasised in the source. No other editorial changes.

The **only** permitted exception is the compulsory **summary tags** (see Step 2 → *Summary tags*): a 4–5 word plain-language summary added after the name of each **Subterfuge (ploy)**, each **faction rule**, each **operative ability / aptitude / action**, and each **faction equipment item**. These summaries are the single place on the sheet where you write your own words instead of the source's — nothing else may deviate from the source wording.

---

## Step 1 — Fetch the page

Download the team's French PDF from the Warhammer Community downloads list (the page loads its list
from `POST /api/search/downloads/` with `{"index":"downloads_v2","gameSystem":"kill-team","language":"French"}`;
files live under `https://assets.warhammer-community.com/<file>`), then extract **all visible text verbatim**
(e.g. `pypdf` text extraction). Read the *Journal de Bord* pages too, but remember the datacard text in
that same PDF wins whenever an older erratum contradicts it. Extract:

- Kill team name, archetype (e.g. Recherche et destruction / Infiltration)
- Faction keywords (e.g. CHAOS · HERETICUS ASTARTES · NIGHT LORDS)
- Composition rules (how many agents, which ones are unique, which are unlimited)
- All faction rules (names + full descriptions)
- All operative profiles:
  - Name
  - Stats: LPA, M, SVG, PV
  - All weapon rows: name, A, T, D/DC, and the Règles column exactly as written
    - Note: only include range (e.g. `Portée 8"`) if it appears in the Règles column — do NOT invent ranges
    - Mark each weapon as TIR (ranged) or MEL (melee) based on whether it has a Portée rule
  - All abilities: name, cost (PA if any), PSYCHIQUE tag if present, full description verbatim
- All strategic ploys (Subterfuges Stratégiques): name, cost in PC, full description verbatim
- All firefight ploys (Subterfuges d'Affrontement): name, cost in PC, full description verbatim
- All faction equipment: name, full description verbatim

---

## Step 2 — Build the HTML file

Create a single self-contained `.html` file (no external dependencies).

### Layout structure (top to bottom)

```
Header bar
  └── Kill team name (h1) + archetype subtitle + faction keyword tags

Top row (2 columns)
  ├── Composition box
  └── Faction Rules (2-column grid, one cell per rule) — each rule name + 4–5 word summary tag

Ploys (2 columns side by side)
  ├── Subterfuges Stratégiques (left) — each ploy name + 4–5 word summary tag
  └── Subterfuges d'Affrontement (right) — each ploy name + 4–5 word summary tag

Operatives grid (auto-fill, ~340px min per card)
  └── One card per operative — each ability/action name + 4–5 word summary tag

Équipement de Faction (auto-fill grid)
  └── One cell per item — each equipment name + 4–5 word summary tag

Règles des Armes (weapon rules glossary — COMPULSORY, multi-column)
  └── One short entry per weapon rule used by this team (weapon profiles OR other rules text)

Footer
  └── Source + weapon-rules source (e.g. "Source : Règles d'Équipe Griffe Némésis, MAJ 28/10/2026 (warhammer-community.com/downloads/kill-team) · Règles des armes : Règles Abrégées de Kill Team (warhammer-community.com)")
```

### Operative card structure (top to bottom)

```
Header row: Name | [Chef badge if leader]
Stat bar: LPA | M | SVG | PV
Weapon table: Arme | A | T | D/DC | Règles
Abilities (if any): Name [cost] [Psychique tag]
                    [4–5 word summary tag — COMPULSORY]
                    + indented verbatim description
```

### Ploy row structure

```
[colour pip / left border] | [Name]
                             [4–5 word summary tag — COMPULSORY]
                             [indented verbatim description]
```

### Summary tags — COMPULSORY (hard constraint)

After the name of **every** of the following, add a short **4–5 word** plain-language summary of what it does — on the same line as the name, or as a small subline beneath it. This applies to:

- every **Subterfuge Stratégique** and **Subterfuge d'Affrontement** (ploy),
- every **faction rule** (Règles de Faction),
- every **operative ability / aptitude / action** (including PA actions),
- every **faction equipment** item.

Examples of the tone: `boost offensif`, `boost défensif`, `soin`, `protection contre estropié`, `relance de défense`, `repositionnement`, `dégâts de zone`, `mouvement gratuit`.

- These tags are **the only exception to constraint #2** — they are your own summary, not source text. Everything else stays verbatim.
- Style them so they read as meta, not rule text (small italic, in the element's accent colour where one exists — e.g. ploy blue/red, ability purple, equipment gold), so no one mistakes a summary for the source wording.
- Keep each to 4–5 words; a summary must **not** replace or truncate the full verbatim description, which still appears below/after it.
- This adds a lot of vertical text, so it is applied before the final fit check — expect to tighten print CSS (Step 5 / Step 7) and re-verify the one-page constraint afterwards.

### Weapon rules glossary — COMPULSORY

Every sheet **must** include a small French weapon-rules explainer ("RÈGLES DES ARMES") near the footer — a short glossary defining rules such as Brutale, Perforante x, Choc, Déflagration x, Fatale, Portée x, etc.

- **Source (verbatim):** copy the definitions word-for-word from the "RÈGLES DES ARMES" section of the latest **Règles Abrégées de Kill Team** (Kill Team Lite Rules), downloaded from https://www.warhammer-community.com/en-gb/downloads/kill-team/ (use the French `..._kt_lite_rules_...pdf`, e.g. https://assets.warhammer-community.com/fre_jul25_kt_lite_rules-nbkiv4eyi5-7p2ihqalg2.pdf — always check the downloads page for a newer edition first).
- **Only include rules actually used:** add a glossary entry **only** for a weapon rule that appears either in the *Règles* column of at least one weapon profile, **or** in any other rules text for this team (Subterfuges / ploys, agent aptitudes & actions, or the main faction rule). Do **not** dump the full rules list. A parameterised rule keeps its `x` form (e.g. `Perforante x`, `Létale x+`) and the single official entry that already covers its variants (e.g. the `Perforante x` entry covers *Perforante Critiques x*).
- **Exclude:** any weapon rule not referenced anywhere for this team, and bespoke weapon abilities marked with `*` and defined on the operative's own card (e.g. *Bannissement Dimensionnel*). Beware of an ability that merely shares a rule's name rather than referencing the rule (e.g. the *Vermine Inexorable* aptitude is not a reference to the *Inexorable* weapon rule).
- **Layout:** render as a multi-column block (`column-count`) with the rule name bold; keep it very compact in print (~4.4–5px) — this section is added last, so re-verify the one-page constraint (Step 7) after adding it.
- **Footer:** cite the weapon-rules source alongside the kill team source URL.

---

## Step 3 — Content rules (what to include / exclude)

**Include:**
- Full rule text verbatim (do not paraphrase)
- Weapon rules exactly as listed in the source Règles column
- `Portée X"` in the Règles column only if the source lists it
- TIR / MEL badge on each weapon name

**Exclude (redundant content):**
- `Night Lord` / faction suffix in each operative name — it's in the header
- `32 pts` per operative — all identical, not useful during play
- `×1` / `Illimité` limit badges — stated once in the Composition box
- Keywords rows at the bottom of each card — faction is obvious from context
- Outer section title "Subterfuges" — the column headers are sufficient
- Outer section title "Agents" — cards are self-evident

---

## Step 4 — Theme

Light theme:
- Background: `#f4f2ee` (page), `#ffffff` (cards), `#eeece8` (headers/bars)
- Borders: `#d4d0cb`
- Text: `#1c1a16` (main), `#6a6258` (dim/secondary)
- Accent (purple): `#2e1a5e` (dark), `#5c3a96` (mid)
- Strategy ploys: blue tint (`#1a3464` / `#e6ecf6`)
- Firefight ploys: red tint (`#6e1a1a` / `#f6e6e6`)
- Leader card: gold tint (`#6a4e08` / `#fdf4dc` / `#c8a020`)
- TIR badge: blue-on-blue-bg
- MEL badge: red-on-red-bg
- Ability names: mid purple
- Equipment names: gold

---

## Step 5 — Print (landscape, single page)

The goal is to fit the entire faction on **one A4 landscape page**.

```css
@page { size: landscape; margin: 0; }   /* margin via body padding, NOT @page — see #1c */

@media print {
  * { -webkit-print-color-adjust: exact; print-color-adjust: exact; }
  body { font-size: 5.3px; background: #fff; line-height: 1.0; padding: 10mm; }  /* padding = printer-safe margin; 5.3px base = 4pt floor */
  .page { padding: 3px 0 0; max-width: 100%; }
}
```

The printer-safe 10mm margin (**hard constraint #1c**) is applied as **`body` padding** (which wraps header + `.page` + footer), not `@page { margin }` — Chrome's PDF engine often ignores `@page` margins and prints edge-to-edge, and `.page` padding would leave the header/footer bleeding off the page. With `body` padding the content area is ≈ 277 × 190 mm on A4 landscape and a uniform margin renders on all four sides.

**Fitting technique (how these sheets were tuned):**
1. Set every text element to the 4pt floor (`5.3px`) — except the glossary (`.wr-def`), which may go down to ~`4px` (see #1b).
2. If it overflows one page, reclaim height *without* touching font size: drop `line-height` toward `1.0`, then trim `padding`/`margin`/`gap`, then add glossary columns. Densest sheets (e.g. 11-operative Deathwatch) need `line-height: 1.0` and tight padding; small teams don't.
3. If it *under*-fills (big empty band at the bottom), spend the slack on readability: raise `line-height` back toward `1.2` and enlarge the glossary toward `5.3px`. Tune per sheet.
4. Never use `opacity` on text (blurry print — see #1b).

### Layout changes in print

| Section | Screen layout | Print layout |
|---|---|---|
| Header | full padding | single flex line, h1 11px, 2px padding |
| Info band | top-row (2 cols) + ploys (2 cols) stacked | **4-col horizontal band** |
| Operatives (≤8) | auto-fill ~340px | **repeat(4, 1fr)**, gap 3px |
| Operatives (9–12) | auto-fill ~340px | **repeat(6, 1fr)**, gap 2px — see Large roster below |
| Equipment | auto-fill ~240px | **repeat(4, 1fr)** |

### Large roster strategy (9+ operatives)

When a faction has more than 8 operatives, 4 columns = 3+ rows which overflows the page. Switch to 6 columns to stay at 2 rows, and tighten all print sizes:

```css
/* Large roster override — 6 cols keeps 11 ops in 2 rows */
.ops-grid { grid-template-columns: repeat(6, 1fr); gap: 2px; }
body { font-size: 6.5px; line-height: 1.1; }
.sv { font-size: 7px; }
.op-name { font-size: 5.5px; }
table.wt { font-size: 6px; }
table.wt td { padding: 1px 2px; }
.ab p, .ab ul li { font-size: 5.5px; line-height: 1.1; }
.ploy-text p { font-size: 5.5px; }
/* Reduce info-band gap and padding to compensate for tighter body font */
.info-band { gap: 3px; margin-bottom: 3px; }
.section { margin-bottom: 3px; }
```

**Rule of thumb:** count total operatives before writing. If > 8, use the large-roster CSS block from the start.

### Critical trick — 4-column info band

Wrap the top-row div and the ploys section div in a single `<div class="info-band">`. In print, use `display: contents` on the children so their children become direct grid items:

```css
.info-band { display: grid; grid-template-columns: 1fr 2.2fr 1.6fr 1.6fr; gap: 4px; align-items: start; margin-bottom: 4px; }
.top-row, .ploys-section, .ploys-row { display: contents; }
```

This places composition, faction rules, strategic ploys, and firefight ploys **side by side** in one row instead of two stacked rows — the single biggest height saving.

The four columns are:
1. Composition box
2. Faction rules (internally still a 2-col grid)
3. Subterfuges Stratégiques (4 ploys stacked)
4. Subterfuges d'Affrontement (4 ploys stacked)

### Other tricks for fitting vertically

**Hide ploy group titles** — pip colour already distinguishes strategy (blue) vs firefight (red):
```css
.ploy-group-title { display: none; }
```

**Hide weapon table headers** — A / T / D/DC / Règles is self-evident after one read:
```css
table.wt thead { display: none; }
```

### Font and spacing targets

| Element | Print size |
|---|---|
| Body base | 7px |
| Rules / box body | 6.5px |
| Ploy / ability text | 6px |
| Weapon table | 6.5px |
| Labels (stat bar, badges) | 5.5–6px |
| Line-height | 1.15 |
| All padding | 1–3px |

### Break rules
```css
.op, .ploy-item, .eq, .rule-cell { break-inside: avoid; }
```

---

## CSS class reference

| Class | Role |
|---|---|
| `header` | Top bar (accent bg) |
| `info-band` | Wrapper for top-row + ploys (screen: block; print: 4-col grid) |
| `top-row` | 2-col grid for composition + rules (screen only; `display:contents` in print) |
| `rules-grid` | 2-col grid inside faction rules |
| `ploys-section` | Wrapper div around ploys-row (`display:contents` in print) |
| `ploys-row` | 2-col grid for strategy vs firefight (screen only; `display:contents` in print) |
| `ploy-item.strat` / `.fight` | Blue or red left pip |
| `ops-grid` | Auto-fill card grid |
| `op` / `op.leader` | Operative card (gold border for leader) |
| `stat-bar` | 4-col stat strip |
| `wt` | Weapon table |
| `.wn` | Weapon name cell |
| `.wr` | Weapon rules cell (italic, dim) |
| `.rt.rt-r` / `.rt.rt-m` | TIR / MEL inline badge |
| `.abilities` / `.ab` | Ability block |
| `.ab-head` | Ability name + cost + tag row |
| `.ab-name` | Ability title (purple) |
| `.ab-cost` | AP cost pill |
| `.ab-tag` | PSYCHIQUE green pill |
| `equip-grid` / `.eq` | Equipment 4-col grid |
| `.keywords` | Hidden (`display: none`) |

---

## Step 6 — Register in index.html

After creating the faction HTML file, add a new card to the `faction-grid` in `index.html`:

```html
<a class="faction-card" href="[filename].html">
  <span class="faction-name">[Kill team name]</span>
  <span class="faction-sub">[Subfaction] · [Legion/Chapter/Clan]</span>
  <div class="faction-tags">
    <span class="ftag">[Keyword 1]</span>
    <span class="ftag">[Keyword 2]</span>
  </div>
</a>
```

Also update the **footer** of the faction HTML file to include the exact source URL:

```html
<footer>[Kill team name] · Kill Team · Source : Règles d'Équipe [Kill team name], MAJ [JJ/MM/AAAA] (warhammer-community.com/downloads/kill-team) · Règles des armes : Règles Abrégées de Kill Team (warhammer-community.com)</footer>
```

This allows future updates to be traced back to their source (and its revision date) directly from the printed sheet.

---

## Step 7 — Verify the non-negotiable constraints before shipping

Before considering the sheet done, verify **all** of these explicitly. Do not ship if any fails.

### Automated check (preferred — headless Chrome)

Render the sheet to a PDF at **A4 landscape with the real 10mm margins** and confirm it is exactly one page. This catches overflow objectively (no eyeballing):

```bash
CHROME="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"   # or chrome/chromium
# force A4 for the test (the sheet ships with `size: landscape`; the browser picks A4 at print time)
python3 -c "s=open('FILE.html').read();open('/tmp/t.html','w').write(s.replace('size: landscape','size: A4 landscape'))"
"$CHROME" --headless=new --disable-gpu --no-pdf-header-footer --print-to-pdf=/tmp/t.pdf "file:///tmp/t.html"
python3 -c "import re;print('pages',re.findall(rb'/Count\s+(\d+)',open('/tmp/t.pdf','rb').read()))"   # must be 1
```

Checklist (all must hold):
- **Page count is exactly 1** at A4 landscape (constraint #1).
- **Margin ≥ 10mm on all four sides (constraint #1c).** Page-count does NOT verify this — a header/footer bleeding off-page still counts as one page. Rasterise the PDF (`sips -s format png t.pdf --out t.png`) and measure the white border on each edge (scan for the first/last non-white row & column). All four must be ≈10mm. If any edge is ~0, the margin is on `.page` instead of `body`, or `@page { margin }` was (silently) ignored.
- **No text below the 4pt floor** (`5.3px`) except the glossary, which is ≥ `4px` (constraint #1b). Grep the `@media print` block for the smallest `font-size`.
- **No blurry text:** every text run must be *extractable* from the PDF. If a word isn't (e.g. `pdftotext`/`pypdf` can't find it), it was rasterised — almost always because of `opacity`/transparency on that element. Remove the transparency (use a solid colour) and re-check.
- **Verbatim intact:** the only non-source text is the summary tags; nothing else changed.

### Manual spot-check (optional)

Open in a browser, `Ctrl/Cmd+P`, paper **A4** / orientation **Landscape** / margins **None** (the sheet supplies its own 10mm via `.page` padding — setting the dialog to 10mm too would double it), disable browser headers/footers, confirm 1 page, a visible ~10mm white border on all sides, and that the small text is legible.

If it overflows: reclaim via `line-height`/padding/margins — never by dropping text below 4pt (glossary below ~3pt) and never by shrinking the 10mm margin. If it under-fills, spend the slack on readability (see #1b).
