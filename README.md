# ⚡ Circuit Simulator

An interactive, browser-based electronics simulator covering core circuit concepts — built as a single self-contained HTML file with zero dependencies.

---

## 🖥️ Live Demo

> Open `index.html` directly in any modern browser. No server, no install, no build step required.

---

## ✨ Features

The app is organized into four simulation modules, each with real-time interactive controls:

### 1. 🔵 Ohm's Law — `V = I · R`
- Adjust **Voltage** (0–24 V) and **Resistance** (1–20 Ω) via sliders
- Instantly calculates **Current**, **Power**, and **Energy per minute**
- Animated SVG circuit diagram with moving electrons
- Configurable decimal precision (0–3 places)

### 2. 🔗 Series Resistors
- Add up to 6 resistors (any value) to a series circuit
- Calculates total resistance, current, and **individual voltage drops**
- Visual bar chart showing the voltage distribution across each resistor

### 3. ⚡ Parallel Resistors
- Add up to 6 resistors to a parallel circuit
- Calculates equivalent resistance, total current, and **per-branch current**
- Visual bar chart showing current distribution across branches

### 4. 🔋 Capacitor Charging — `V(t) = V₀(1 − e^(−t/τ))`
- Adjust supply voltage (1–24 V), resistance (100–10,000 Ω), and capacitance (10–1,000 µF)
- Live **time-constant (τ)** and 5τ calculation
- Animated charging progress bar + canvas chart with real-time dot tracking

### 5. 🔥 Power Equation
- Two-slider control for Voltage and Current
- Shows all three power forms: `P = VI`, `P = I²R`, `P = V²/R`
- Calculates daily / monthly energy consumption and estimated electricity cost (BDT)

---

## 📸 Preview

| Ohm's Law | Capacitor Charging |
|---|---|
| Animated circuit with electron flow | Canvas curve with live τ marker |

---

## 🗂️ Project Structure

```
index.html          # Entire app — HTML, CSS, and JS in one file
```

Each module is self-contained inside clearly delimited `<style>`, `<section>`, and `<script>` blocks, making them easy to read or extract individually.

---

## 🛠️ Built With

| Technology | Usage |
|---|---|
| Vanilla JavaScript | All simulation logic and DOM updates |
| HTML5 Canvas | Capacitor charging curve chart |
| SVG | Animated circuit diagrams |
| CSS Custom Properties | Dark theme design system |
| Google Fonts | DM Serif Display · DM Mono · Outfit |

No frameworks. No bundlers. No npm.

---

## 🚀 Getting Started

```bash
# Clone the repo
git clone https://github.com/your-username/circuit-simulator.git

# Open in browser
open index.html
```

Or just download `index.html` and double-click it.

---

## 📐 Formulas Covered

| Concept | Formula |
|---|---|
| Ohm's Law | `V = I × R` |
| Series Resistance | `R_total = R₁ + R₂ + … + Rₙ` |
| Parallel Resistance | `1/R_total = 1/R₁ + 1/R₂ + …` |
| Capacitor Charging | `V(t) = V₀(1 − e^(−t/τ))` |
| Time Constant | `τ = R × C` |
| Power | `P = VI = I²R = V²/R` |

---

## 📄 License

MIT — free to use, modify, and distribute.
