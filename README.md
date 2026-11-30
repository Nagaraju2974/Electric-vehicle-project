# EV Dashboard

A single-file, browser-based **Electric Vehicle (EV) Dashboard** built with HTML, CSS, and JavaScript. It provides real-time-style visualisations and key metrics for monitoring an electric vehicle's status and performance.

---

## Features

- **Battery Status** — Live state-of-charge (SoC) indicator with estimated range.
- **Charging Info** — Current charging rate, time-to-full, and charging history.
- **Energy Consumption** — Trip and lifetime energy usage graphs.
- **Motor / Drive Stats** — Speed, power output, and regenerative braking data.
- **Temperature Monitoring** — Battery and motor temperature gauges.
- **Trip Summary** — Distance, efficiency (km/kWh), and CO₂ saved vs ICE equivalent.
- **Responsive Layout** — Works on desktop and tablet browsers without any build step.

---

## File Structure

```
EV_Dashboard.html   ← Single self-contained file (HTML + CSS + JS inlined)
README.md           ← This file
```

---

## Getting Started

### Prerequisites

- Any modern browser (Chrome 90+, Firefox 88+, Edge 90+, Safari 14+).
- No server, build tool, or package manager required.

### Run Locally

1. Download or clone this repository.
2. Open `EV_Dashboard.html` in your browser:
   ```
   # Windows
   start EV_Dashboard.html

   # macOS
   open EV_Dashboard.html

   # Linux
   xdg-open EV_Dashboard.html
   ```
3. The dashboard loads immediately — no internet connection needed.

---

## Customisation

| What to change | Where to look in the file |
|---|---|
| Vehicle name / model | `<title>` tag and header section |
| Battery capacity (kWh) | JavaScript constants near the top |
| Colour theme | CSS custom properties (`:root { --accent: … }`) |
| Mock data / live data feed | The `data` object / `fetch` calls in the `<script>` block |

---

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and semantic markup |
| CSS3 | Layout, theming, responsive design |
| Vanilla JavaScript (ES6+) | Interactivity and data updates |
| Canvas / SVG *(if used)* | Gauges and chart rendering |

> No external frameworks or CDN dependencies — the dashboard runs fully offline.

---

## Browser Compatibility

| Browser | Minimum Version |
|---|---|
| Google Chrome | 90 |
| Mozilla Firefox | 88 |
| Microsoft Edge | 90 |
| Apple Safari | 14 |

---

## Contributing

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/my-change`
3. Commit your changes: `git commit -m "Add my change"`
4. Push and open a Pull Request.

---

## License

This project is released under the [MIT License](https://opensource.org/licenses/MIT).
