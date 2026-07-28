# Kill Team One-Pager — Build Plan

Source pattern: `https://kt.wargamebuilder.com/fr/killteam/view/[ID]`

---

## Non-negotiable constraints

**1. Fits on one A4 landscape page when printed.**
Every layout, font size, and spacing decision must serve this goal. If content overflows, reduce padding, font size, or restructure the layout — never remove gameplay-relevant content.

**2. Exact wording from the source.**
Every rule, ability, ploy, and equipment description must be copied verbatim from kt.wargamebuilder.com. Do not paraphrase, summarise, or rewrite. Bold tags may be added on terms already emphasised in the source. No other editorial changes.

The **only** permitted exception is the compulsory **summary tags** (see Step 2 → *Summary tags*): a 4–5 word plain-language summary added after the name of each **Subterfuge (ploy)**, each **faction rule**, each **operative ability / aptitude / action**, and each **faction equipment item**. These summaries are the single place on the sheet where you write your own words instead of the source's — nothing else may deviate from the source wording.

---

## Step 1 — Fetch the page

Use the Agent tool (general-purpose) to fetch the URL and extract **all visible text verbatim**:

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
  └── Source URL + weapon-rules source (e.g. "Source : kt.wargamebuilder.com/fr/killteam/view/56 · Règles des armes : Règles Abrégées de Kill Team (warhammer-community.com)")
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
@page { size: landscape; margin: 8mm 10mm; }

@media print {
  * { -webkit-print-color-adjust: exact; print-color-adjust: exact; }
  body { font-size: 7px; background: #fff; line-height: 1.15; }
  .page { padding: 3px 0 0; max-width: 100%; }
}
```

Use `margin: 8mm 10mm` (top/bottom 8mm, left/right 10mm) — most modern printers (inkjet and laser) require only 3–6mm minimum, so 10mm covers virtually all printers including older office lasers.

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
<footer>[Kill team name] · Kill Team 2024 · Source : kt.wargamebuilder.com/fr/killteam/view/[ID]</footer>
```

This allows future updates to be traced back to their source directly from the printed sheet.

---

## Step 7 — Verify the non-negotiable constraints that it fits on one A4 landscape page 

Before considering the faction sheet done, check this constraint explicitly.

Open the HTML file in a browser and trigger print preview (`Ctrl+P` / `Cmd+P`):

- Set paper size to **A4**, orientation **Landscape**
- Set margins to **Custom** matching the `@page` values (`8mm` top/bottom, `10mm` left/right)
- Disable headers and footers (browser-added ones, not the page footer)
- Confirm the page count is **exactly 1**

If it overflows: reduce font sizes, padding, or gaps in `@media print` — do not remove content.

Do not ship the sheet if this constraint is not met.
