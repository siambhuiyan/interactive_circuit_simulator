# Circuit Simulator — Developer Guide

## How to deploy on GitHub Pages (step by step)

### Step 1 — Create a GitHub account
Go to https://github.com and sign up if you haven't already.

### Step 2 — Create a new repository
1. Click the **+** button (top right) → **New repository**
2. Name it: `circuit-simulator` (or anything you like)
3. Set it to **Public** (required for free GitHub Pages)
4. Check **"Add a README file"**
5. Click **Create repository**

### Step 3 — Upload your file
1. In your new repo, click **Add file** → **Upload files**
2. Drag and drop `index.html` into the upload box
3. Scroll down, write a commit message like `Add simulator`
4. Click **Commit changes**

### Step 4 — Enable GitHub Pages
1. Go to your repo → **Settings** tab
2. In the left sidebar, click **Pages**
3. Under **Source**, select **Deploy from a branch**
4. Set Branch to **main**, folder to **/ (root)**
5. Click **Save**

### Step 5 — Visit your live site
After ~60 seconds, your site will be live at:
```
https://YOUR-USERNAME.github.io/circuit-simulator/
```
GitHub shows you the exact URL in the Pages settings.

---

## How to add a NEW module (no rewriting needed)

The codebase is split into clearly labelled blocks. To add, say, an **Inductor** module:

### 1. Add a tab button (in the HTML, inside `.tab-nav`)
```html
<button class="tab-btn" data-module="inductor" role="tab">
  <span class="tab-icon">〰</span> Inductor
</button>
```

### 2. Add a section panel (in `<main>`, after the last `</section>`)
```html
<section id="mod-inductor" class="module-panel" role="tabpanel">

  <div class="card">
    <div class="sim-grid">
      <div class="sim-left">
        <div class="eq-hero">V = L · dI/dt</div>

        <!-- Add your sliders using the shared .slider-row pattern -->
        <div class="slider-block">
          <div class="slider-row">
            <span class="slider-sym">L</span>
            <span class="slider-readout" id="ind-l-out">10</span>
            <div class="slider-wrap">
              <input type="range" id="ind-l" min="1" max="100" step="1" value="10"
                     data-color="#22d3ee" data-min="1" data-max="100" />
              <div class="slider-ticks"><span>1</span><span>50</span><span>100 mH</span></div>
            </div>
            <span class="slider-unit">mH</span>
          </div>
        </div>

        <!-- Result box -->
        <div class="result-box">
          <div class="result-eq">
            <span class="result-sym">τ</span>
            <span class="result-op">=</span>
            <span class="result-answer c-cyan" id="ind-tau">—</span>
          </div>
        </div>

      </div>
      <div class="sim-right">
        <!-- SVG or chart goes here -->
      </div>
    </div>
  </div>

</section>
```

### 3. Add a module script (at the bottom of the file, before `</body>`)
```html
<script id="module-inductor">
(function() {
  let L_mH = 10;

  function update() {
    document.getElementById('ind-l-out').textContent = L_mH;
    setSliderGradient(document.getElementById('ind-l'), '#22d3ee');
    // your calculations here
  }

  document.getElementById('ind-l').addEventListener('input', function() {
    L_mH = +this.value; update();
  });

  update();
})();
</script>
```

That's it. The tab system picks it up automatically via `data-module="inductor"` matching `id="mod-inductor"`.

---

## File structure

```
index.html
  │
  ├── <style id="base-styles">        ← shared CSS design tokens & layout
  │
  ├── <header>                        ← site title (edit freely)
  │
  ├── <div class="tab-nav-wrap">      ← tab buttons (add one per module)
  │     └── .tab-btn[data-module=X]
  │
  ├── <main>
  │     ├── <section id="mod-ohms">   ← Module 1: Ohm's Law
  │     ├── <section id="mod-series"> ← Module 2: Series R
  │     ├── <section id="mod-parallel"> Module 3: Parallel R
  │     ├── <section id="mod-cap">    ← Module 4: Capacitor
  │     └── <section id="mod-power">  ← Module 5: Power
  │
  ├── <script id="base-engine">       ← tab switching + shared helpers
  │     setSliderGradient(el, color)  ← call this after any slider update
  │     bindDpGroup(groupEl, fn)      ← wire up decimal-place buttons
  │
  ├── <script id="module-ohms">       ← self-contained, IIFE
  ├── <script id="module-series">     ← self-contained, IIFE
  ├── <script id="module-parallel">   ← self-contained, IIFE
  ├── <script id="module-capacitor">  ← self-contained, IIFE
  └── <script id="module-power">      ← self-contained, IIFE
```

## Shared helper functions (provided by base-engine)

| Function | What it does |
|---|---|
| `setSliderGradient(inputEl, '#hexcolor')` | Fills the slider track up to the thumb in the given color. Call after any value change. |
| `bindDpGroup(groupEl, callback)` | Wires `.dp-btn` buttons inside a group element. Callback receives the chosen decimal count. |

## CSS classes you can reuse in any module

| Class | Purpose |
|---|---|
| `.sim-grid` | Two-column layout (controls left, diagram right) |
| `.sim-left` / `.sim-right` | Panels inside sim-grid |
| `.eq-hero` | Large italic equation display |
| `.slider-row` | A labeled slider with readout and unit |
| `.result-box` | Styled equation result area |
| `.stats-row` | 2-column grid of stat pills |
| `.stat-pill` | Single stat with label and value |
| `.info-grid` | Responsive card grid for info cards |
| `.info-card` | Individual info card |
| `.formula-chip` | Monospaced code chip |
| `.dp-btn` | Decimal-place selector button |
| `.add-btn` / `.rm-btn` | Add/remove action buttons |
| `.r-table` | Styled resistor data table |
| `.charge-bar-wrap` + `.charge-bar` | Animated fill bar |
| `.c-blue/green/amber/red/purple/cyan` | Semantic text colors |

## Updating the site on GitHub (after first deploy)

1. Edit `index.html` on your computer
2. Go to your repo on GitHub
3. Click on `index.html` → pencil icon (Edit) — or drag-upload the new file
4. Commit the change
5. Wait ~30–60 seconds → your live site updates automatically
