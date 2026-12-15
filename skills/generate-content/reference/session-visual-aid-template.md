# Nexudus Session Visual Aid — Template & Guidelines

A **Session Visual Aid** is a single self-contained HTML page that runs *alongside* a Training
Script. Where the Training Script is the word-for-word thing the trainer reads, the Visual Aid is
the thing on the screen behind them: a tabbed, click-through companion that turns each session
section into a visual "slide" the trainer flips through live.

**Generate one whenever a Training Script is requested.** They are a pair — same feature, same
sections, two formats. If a Training Script is produced, produce its Visual Aid too unless the
user says otherwise.

Real example: `training-scripts/Marketing Tools - Session Visual Aid.html`. Load it before
generating — it takes precedence over this template for anything it shows.

---

## What it is

- **One HTML file**, no build step, no external JS/CSS libraries. All styles inline in `<style>`,
  all behaviour in one `<script>` at the bottom.
- **Tabbed navigation.** Each major section of the session is a numbered tab; clicking a tab (or
  pressing ← / → or 1–9) swaps the visible panel. This is what makes it feel like slides.
- **Visual-first.** Short punchy copy, cards, grids, colour-coded tags, flow strips, big numbers,
  and product screenshots. Never walls of text — if a point needs a paragraph, it belongs in the
  Training Script, not here.
- **Self-contained assets.** Fonts, the logo, icons and screenshots live under `assets/` next to
  the file. Reference them with relative paths.

---

## Design system

### Fonts

Two typefaces, loaded from `assets/workflows-deck/fonts/` via `@font-face`:

- **Parkinsans** — headings, kickers, tabs, numbers, badges. Weights 400/500/600.
- **Poppins** — body copy. Weights 400/500/600.

```html
@font-face { font-family: "Parkinsans"; src: url("assets/workflows-deck/fonts/Parkinsans-Regular.ttf") format("truetype"); font-weight: 400; }
@font-face { font-family: "Parkinsans"; src: url("assets/workflows-deck/fonts/Parkinsans-Medium.ttf") format("truetype"); font-weight: 500; }
@font-face { font-family: "Parkinsans"; src: url("assets/workflows-deck/fonts/Parkinsans-SemiBold.ttf") format("truetype"); font-weight: 600; }
@font-face { font-family: "Poppins"; src: url("assets/workflows-deck/fonts/Poppins-Regular.ttf") format("truetype"); font-weight: 400; }
@font-face { font-family: "Poppins"; src: url("assets/workflows-deck/fonts/Poppins-Medium.ttf") format("truetype"); font-weight: 500; }
@font-face { font-family: "Poppins"; src: url("assets/workflows-deck/fonts/Poppins-SemiBold.ttf") format("truetype"); font-weight: 600; }
```

### Colour palette (CSS custom properties)

```css
:root {
  --orange: #FE4D00;        /* brand accent, active states, emphasis */
  --orange-pale: #FFF2EC;
  --orange-light: #FFDACC;
  --blue: #5757F4;
  --blue-pale: #F1F4FF;
  --green: #28B95F;
  --green-dark: #1C8A46;
  --green-pale: #E0FFF0;
  --pink: #FF4F95;
  --pink-dark: #D42A6F;
  --pink-pale: #FFF0F5;
  --navy: #212C6A;          /* primary heading / dark surface colour */
  --white: #FDFDFD;
  --bg: #F8F8F8;            /* page background */
  --border: #D6D4CE;
  --text-grey: #535060;     /* default body text */
  --medium-grey: #98989F;
  --black: #151515;         /* strong/emphasis text */
  --font-head: "Parkinsans", sans-serif;
  --font-body: "Poppins", sans-serif;
}
```

**Colour rules:**
- **Navy** is the structural dark — hero background, headings, table headers, dark cards, badges.
- **Orange** is the single accent — active tab number, kickers, "hot" flow chips, key-point boxes,
  step counters. Use it sparingly so it stays loud.
- **Green / Blue / Pink / Orange pastels** are the four category colours. When a session groups
  things (e.g. tools by autonomy A/B/C/D), assign one pastel per group and stay consistent across
  every component (tags, letters, pills, cards).
- Body text is `--text-grey`; anything important is `--black` via `<strong>`.

### Base

```css
* { margin: 0; padding: 0; box-sizing: border-box; }
body { font-family: var(--font-body); background: var(--bg); color: var(--black); font-size: 18px; line-height: 1.6; }
```

---

## Page shell (copy verbatim, adapt content)

The overall structure is fixed: a navy **hero** containing the logo, title and the tab bar, then a
`<main>` of hidden **panels**, then the **lightbox** and footer, then the script.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[Feature Name] — Session Visual Aid</title>
  <style>/* @font-face + :root + all component CSS — see below */</style>
</head>
<body>

<header class="hero">
  <div class="hero-inner">
    <img class="logo" src="assets/workflows-deck/Logo.png" alt="Nexudus">
    <div class="hero-label">Nexudus Flow &amp; Members Portal · Training Session</div>
    <h1>[Feature name] — <em>[one-line hook]</em></h1>
    <p class="hero-sub">[Section A] → [Section B] → [Section C] → [Section D]</p>
  </div>
  <nav class="tabs" role="tablist">
    <button class="tab active" data-panel="intro"><span class="num">1</span>Intro</button>
    <button class="tab" data-panel="[id]"><span class="num">2</span>[Label]</button>
    <!-- …one button per panel, numbered in order… -->
  </nav>
</header>

<main>
  <!-- First panel gets class="panel active"; all others class="panel" -->
  <section class="panel active" id="panel-intro">
    <div class="panel-head">
      <div class="kicker">Intro</div>
      <h2>[Panel heading]</h2>
      <p>[One or two sentence lead-in.]</p>
    </div>
    <!-- panel body: components below -->
  </section>

  <section class="panel" id="panel-[id]">
    <div class="panel-head">
      <div class="kicker">[Kicker]</div>
      <h2>[Panel heading]</h2>
      <p>[Lead-in.]</p>
    </div>
    <!-- body -->
  </section>
  <!-- …repeat per tab… -->
</main>

<!-- Screenshot lightbox (required) -->
<div class="lightbox" id="lightbox">
  <button class="close">Close</button>
  <img src="" alt="">
</div>

<div class="footer-watermark">Nexudus · [Feature Name] Training</div>

<script>/* tab switching + lightbox + keyboard — see below */</script>
</body>
</html>
```

### Hero

- Navy background with a faint orange quarter-circle top-right (`.hero::after`).
- `.logo` — white version of the Nexudus logo (`filter: brightness(0) invert(1)`).
- `.hero-label` — small uppercase orange eyebrow, e.g. "NEXUDUS FLOW & MEMBERS PORTAL · TRAINING SESSION".
- `h1` — large Parkinsans title; wrap the hook phrase in `<em>` (renders orange, not italic).
- `.hero-sub` — a muted one-line map of the session, sections separated by "→".

### Tabs

- Live inside the hero, directly under the title. One `<button class="tab">` per panel.
- Each has a circular `.num` badge (1, 2, 3…) and a short label. Keep labels ≤ ~14 chars so they
  fit on one row; the bar wraps gracefully if not.
- The first tab and its panel get `active`. Tab order = panel order = the session's flow.
- Active tab: page-background fill with navy text and an orange number badge.

### Panels

- One `<section class="panel" id="panel-[id]">` per tab. `data-panel` on the button must match the
  id suffix (`panel-` + value).
- Every panel opens with a `.panel-head`: `.kicker` (uppercase orange eyebrow) + `h2` + optional
  lead `<p>`.
- Only one panel is displayed at a time (`.panel.active { display:block }`).

---

## Component library

Use these building blocks to compose panel bodies. Copy the relevant CSS.

### Grids

```html
<div class="grid grid-3">…</div>   <!-- also grid-2, grid-4, grid-5, grid-split (1.1fr 1fr) -->
```
Responsive: collapses to fewer columns / one column at 1100px and 900px.

### Cards

```html
<div class="card">            <!-- white, bordered, rounded -->
  <img class="icon" src="assets/workflows-deck/icons/wand.png" alt="">
  <h4>Card title</h4>
  <p>Short copy.</p>
  <ul><li>Bullet</li></ul>
</div>
```
Coloured variants: `card orange|blue|green|pink` (pastel fill) and `card navy` (dark, white text).
`.icon` is a 44px image above the title.

### Category tags & letters (A–D)

For grouping tools/concepts into up to four colour-coded categories:

```html
<span class="tag a">A</span>          <!-- small pill: green/blue/pink/orange for a/b/c/d -->
<span class="letter a">A</span>       <!-- large 54px rounded square, solid colour -->
<span class="tool-pill a">Label<small>sub-text</small></span>  <!-- pill with a caption line -->
```
Map each category to exactly one letter class and keep it identical everywhere it appears.

### Numbered steps

```html
<ol class="steps">            <!-- add class "navy" for navy counters instead of orange -->
  <li><span>Step copy — <strong>bold the important bit</strong>.</span></li>
  <li><span>Next step.</span></li>
</ol>
```
Renders as orange (or navy) circular counters with the copy beside them.

### Flow strip

A horizontal sequence of chips joined by arrows — great for lifecycles and sequences.

```html
<div class="flow">
  <span class="chip muted">Draft</span><span class="arrow">→</span>
  <span class="chip">Start</span><span class="arrow">→</span>
  <span class="chip hot">Launch</span>
</div>
```
`.chip` = navy, `.chip.hot` = orange (the key moment), `.chip.muted` = white outline.

### Section label with rule

A sub-heading inside a panel with a coloured letter/icon and a trailing hairline rule.

```html
<div class="group-label"><span class="letter d">D</span><span class="title">Group label</span><span class="rule"></span></div>
```

### Journey (5-stage)

A row of stage cards for "along the customer's journey" style breakdowns.

```html
<div class="journey">
  <div class="stage"><div class="step-no">Stage 1</div><h4>Title</h4>
    <span class="tool-pill b">Tool<small>what it does</small></span></div>
  <!-- …5 stages… -->
</div>
<div class="anytime"><b>Any time</b><span>Operator-run tools: <strong>Audiences</strong>, <strong>Campaigns</strong>.</span></div>
```

### Big stat

```html
<div class="stat">30 + 30</div>   <!-- 56px orange number, usually inside a card -->
```

### Comparison-group dots

A 20-column grid of squares to visualise a held-back comparison group.

```html
<div class="dots"><i></i><i></i>…<i class="held"></i></div>
<div class="dot-key"><span><i></i>Reached</span><span><i class="held"></i>Held back</span></div>
```

### Tables

```html
<div class="table-wrap"><table>
  <thead><tr><th>Col</th><th>Col</th></tr></thead>
  <tbody><tr><td><strong>Row</strong></td><td>Detail</td></tr></tbody>
</table></div>
```
Navy header row, rounded, first column non-wrapping.

### Screenshots

```html
<figure class="shot">            <!-- add "tall" for max-height + "Click to see it all" overlay -->
  <div class="frame"><img src="assets/[deck]/screens/[name].png" alt="[Description]"></div>
  <figcaption>[Caption explaining what to look at.]</figcaption>
</figure>
```
- `.frame` is `cursor: zoom-in`; clicking opens the lightbox (wired in the script).
- `figure.shot.email` crops email screenshots to start at the message (hides the client header).
- Lay several out with a `.grid grid-2 shot-row` or `grid-3 shot-row`.
- **Always use real screenshot filenames that exist on disk.** Inventing names breaks the images.

### Rule sentence (audience-style logic)

```html
<div class="rule-sentence"><span class="kw">Include</span> anyone who <span class="val">bought 2× in 30 days</span></div>
```
`.kw` = green keyword, `.kw.out` = pink (for "leave out"), `.val` = blue value chip.

### Callouts

```html
<div class="callout"><b>Trainer note</b>Copy for the trainer — not spoken aloud.</div>
```
White box, orange left border, uppercase orange label. Use for trainer notes and side points.

### Key point (highlight box)

```html
<div class="keypoint"><b>Key point</b>The one thing the room must remember.</div>
```
Pale-orange fill with a solid orange border — louder than a callout. For a two-column layout with a
screenshot, wrap in `<div class="grid keypoint-grid">`.

### Watch out

A dashed-top footnote inside a tool/feature block.

```html
<p class="watch"><b>Watch out</b>The gotcha or edge case.</p>
```

### Tool name + trigger tag

Heading row for a tool, with a small navy pill stating what it triggers.

```html
<h4 class="tool-name"><span class="tag a">A</span>Welcome back<span class="trigger">🖥️ Bar under the menu — sends nothing</span></h4>
```

### Spoken line

```html
<blockquote class="say">"The exact words the trainer says here."</blockquote>
```
Large Parkinsans navy quote with an orange left border.

### Question + reveal

An interactive prompt the trainer poses to the room; the answer hides behind a click.

```html
<div class="question">
  <div class="kicker">Over to you</div>
  <p class="q">The question you ask the group?</p>
</div>
<details class="reveal">
  <summary>Reveal</summary>
  <div class="answer"><p>The expected answer, for the trainer.</p></div>
</details>
```
Navy question card; the orange "＋ Reveal" pill toggles the answer (turns to "−" when open).
Add class `light` for a light-background variant.

### Takeaways & covers

```html
<ul class="takeaways"><li><span>Point one — <strong>bold the key term</strong>.</span></li></ul>
<ul class="covers"><li><span><strong>Why we built it</strong>, and the foundations</span></li></ul>
```
`.takeaways` = numbered circles (alternating navy/orange); `.covers` = orange dot bullets. Add
`first` to remove top margin after a panel head.

### Demo scenario cards

For the "See it live" tab — numbered scenario blocks with "look for" chips.

```html
<div class="scenario">
  <div class="badge"><div class="n">1</div><div class="m">3 min</div></div>
  <div class="card">
    <h4>Scenario title</h4>
    <p>What happens.</p>
    <div class="look-for"><span>the Welcome back bar</span><span>the Finish booking button</span></div>
  </div>
</div>
```

---

## Tab / panel conventions

- **8 tabs is the sweet spot** for a 60-min session (see the Marketing Tools example). Map them
  to the session's natural sections. Typical shape:
  1. **Intro** — what the session covers + "Today's session" agenda cards.
  2. **The journey** / why — context and the problem being solved.
  3. **Foundations** — the shared concepts, numbered.
  4. **The tools** / main content — the core, grouped by the session's organising principle.
  5. **Campaigns** / secondary tools.
  6. **The reports** / how it's measured.
  7. **See it live** — the demo scenarios.
  8. **Wrap-up** — takeaways, positioning, objections.
- Number tabs sequentially; keep the number in the `.num` badge and the DOM order in sync.
- **Content parity with the Training Script:** every section in the script should have a panel, but
  the panel carries only the *visual* essence — headings, the key figure, the screenshot, the one
  watch-out. The full explanation stays in the script.
- Keep copy tight: a card body is 1–3 lines; a panel lead is 1–2 sentences.

---

## Behaviour (script — copy verbatim)

```html
<script>
  const tabs = [...document.querySelectorAll('.tab')];
  const panels = [...document.querySelectorAll('.panel')];
  function show(i) {
    tabs.forEach(t => t.classList.remove('active'));
    panels.forEach(p => p.classList.remove('active'));
    tabs[i].classList.add('active');
    document.getElementById('panel-' + tabs[i].dataset.panel).classList.add('active');
    window.scrollTo({ top: 0, behavior: 'smooth' });
  }
  tabs.forEach((tab, i) => tab.addEventListener('click', () => show(i)));
  // Open a tab directly from the URL, e.g. "Visual Aid.html#3"
  const start = parseInt(location.hash.slice(1), 10);
  if (start >= 1 && start <= tabs.length) show(start - 1);

  // Screenshot lightbox
  const lightbox = document.getElementById('lightbox');
  const lightImg = lightbox.querySelector('img');
  document.querySelectorAll('figure.shot .frame').forEach(frame => {
    frame.addEventListener('click', () => {
      const img = frame.querySelector('img');
      lightImg.src = img.src;
      lightImg.alt = img.alt;
      lightbox.classList.add('open');
      lightbox.scrollTop = 0;
    });
  });
  lightbox.addEventListener('click', () => lightbox.classList.remove('open'));

  // Keyboard: arrows move between tabs, 1–9 jump to a tab, Esc closes a screenshot
  document.addEventListener('keydown', e => {
    if (e.key === 'Escape') { lightbox.classList.remove('open'); return; }
    if (lightbox.classList.contains('open') || e.metaKey || e.ctrlKey || e.altKey) return;
    const i = tabs.findIndex(t => t.classList.contains('active'));
    if (e.key === 'ArrowRight' && i < tabs.length - 1) show(i + 1);
    if (e.key === 'ArrowLeft' && i > 0) show(i - 1);
    const n = parseInt(e.key, 10);
    if (n >= 1 && n <= tabs.length) show(n - 1);
  });
</script>
```

Keyboard support matters — the trainer drives it with arrow keys mid-session.

---

## Assets

Keep everything relative to the HTML file:

- `assets/workflows-deck/Logo.png` — Nexudus logo (rendered white in the hero).
- `assets/workflows-deck/fonts/` — Parkinsans + Poppins (6 files).
- `assets/workflows-deck/icons/` — small PNG icons for cards: `wand, history, chat, editor,
  rocket, schedule, team, customers, check, loop, trigger, wait, ai, ai-white`.
- `assets/[deck]/screens/` — product screenshots. **Reuse existing screenshots where possible;
  only reference filenames that actually exist.** If a needed screenshot doesn't exist, leave a
  `[SCREENSHOT — description]` placeholder and flag it for capture.

---

## Generation mechanism

Same as the other types: write a Python script that writes the full HTML to disk, run it with
`python3`. No external dependencies.

**Load before generating:**
- `reference/docx-generation.md` — shared HTML/typography patterns (always)
- `reference/training-script-template.md` — so the panels mirror the script's sections
- `training-scripts/Marketing Tools - Session Visual Aid.html` — the reference example

**Steps:**
1. Build the full `<style>` block from the design system + the components you'll use.
2. Build the hero + tab bar (numbered, in session order).
3. Build each panel using the component library, keeping copy tight.
4. Add the lightbox, footer watermark and the verbatim `<script>`.
5. Verify every `data-panel` matches a `panel-[id]`, every image path exists, and tab count =
   panel count.

---

## File naming

`[Feature Name] - Session Visual Aid.html`

Examples:
- `Marketing Tools - Session Visual Aid.html`
- `Virtual Offices - Session Visual Aid.html`

Save next to its Training Script.
