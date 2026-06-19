# 🌍 Personal Environmental Health Analyzer

An interactive, single-file HTML dashboard that turns live Air Quality Index (AQI) and water-quality data for 10 major Indian cities into a personal environmental health report — covering air, water, skin, hair, sleep, and exercise impact.

**File:** `index.html` — fully self-contained, no build step, no server required.

---

## 🚀 How to Use

1. Download `index.html`.
2. Open it directly in any modern browser (Chrome, Edge, Safari, Firefox).
3. Requires an internet connection on first load only, to pull two CDN resources:
   - Google Fonts (Space Grotesk, Inter, JetBrains Mono)
   - Chart.js (via cdnjs)
4. No installation, no dependencies, no backend.

---

## 📊 What's Inside

### Data
- Live AQI(US), PM2.5, and PM10 readings for **10 cities**: Mumbai, Pune, Ahmedabad, Hyderabad, Kolkata, Chennai, Bangalore, New Delhi, Jaipur, Lucknow.
- A composite **Water Quality Score (0–100)** per city, built from BIS national tap-water compliance testing and CPCB river-pollution status reports.
- Full sourcing and methodology notes are documented in the page footer, including which PM2.5/PM10 values were directly measured vs. mathematically derived from AQI (EPA breakpoint formula).

### Dashboard Sections
| Section | Contents |
|---|---|
| **Hero** | Live AQI gauge for the selected city, city picker chips |
| **Key Metrics** | Average AQI, highest/lowest AQI city, cities analyzed, live health score |
| **Interactive Filters** | City focus, pollutant lens (AQI/PM2.5/PM10), AQI-range slider, health-risk filter, two-city comparison mode |
| **Visualizations** | City ranking bar chart, AQI distribution donut, AQI/PM2.5/PM10 comparison charts |
| **City Detail Card** | AQI, PM2.5, PM10, category, air/water scores and grades for the focused city |
| **Environmental Health Analysis** | Risk-rated (🟢🟡🔴) impact of air quality on lungs, sleep, energy, exercise, long-term health; water quality on hair fall, dryness, scalp, skin, acne, sensitivity |
| **Personal Report Card** | Circular Overall Score (0–100), Air/Water/Hair/Skin grades (A–F) |
| **Insights Panel** | Top 3 cleanest/most polluted cities, biggest anomaly, most surprising observation |
| **Personalized Recommendations** | Daily actions, indoor air, outdoor activity, hair care, skin care, water-quality improvement — all adapt to the selected city's data |
| **Executive Summary** | Auto-generated narrative summary of the full dataset |

### AQI Categories Used
🟢 Good · 🟢 Satisfactory (light) · 🟡 Moderate · 🟠 Poor · 🔴 Very Poor · 🟤 Severe (CPCB national AQI bands)

---

## 🛠 Tech Stack
- Plain HTML / CSS / vanilla JavaScript (no framework, no build tools)
- [Chart.js](https://www.chartjs.org/) for all charts
- Google Fonts: Space Grotesk (display), Inter (body), JetBrains Mono (data)

---

## ⚠️ Disclaimer
This dashboard is for general awareness and educational purposes only. AQI figures are a live snapshot (19 Jun 2026) and fluctuate hourly. Water-quality scores are illustrative composites, not certified lab results for any individual household tap. Health-impact statements reflect general findings from public health literature, not a medical diagnosis — consult a physician or dermatologist for personal decisions.

---

## ✍️ Built With
Claude (Anthropic) — generated as a complete, ready-to-use Claude Artifact / downloadable HTML application.
