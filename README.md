# New Vision — Live UI Demo

<p align="center">
  <strong>Interactive static preview of the New Vision Fuel Calculator & Fleet Admin Dashboard</strong>
</p>

<p align="center">
  <a href="https://bananathewise.github.io/new-vision-demo/"><img src="https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-0969da?style=flat-square&logo=github" alt="Live Demo"></a>
  <img src="https://img.shields.io/badge/i18n-Arabic%20(RTL)%20%26%20English-2ea043?style=flat-square" alt="Bilingual">
  <img src="https://img.shields.io/badge/Mode-Client--Side%20Mock%20Data-8957e5?style=flat-square" alt="Mock Data">
  <img src="https://img.shields.io/badge/Theme-Light%20%26%20Dark-30363d?style=flat-square" alt="Light and Dark Mode">
</p>

Public static preview of both **New Vision** web applications — built UI output with deterministic mock data only (no backend or private source repository included).

## Live Links

| App | Description | Live URL |
|-----|-------------|----------|
| **Portal** | Unified launcher for both apps | [bananathewise.github.io/new-vision-demo](https://bananathewise.github.io/new-vision-demo/) |
| **New Vision · Fuel** | Distance, route, toll & fuel cost calculator PWA | [bananathewise.github.io/new-vision-demo/fuel](https://bananathewise.github.io/new-vision-demo/fuel/) |
| **New Vision · Fleet** | Fleet operations, drivers, maintenance & analytics dashboard | [bananathewise.github.io/new-vision-demo/fleet](https://bananathewise.github.io/new-vision-demo/fleet/) |

## Screenshots

### Portal
![New Vision Portal](docs/screenshots/portal.png)

### Fleet Admin Dashboard
![New Vision Fleet Admin Dashboard](docs/screenshots/fleet.png)

### Fuel & Distance Calculator
![New Vision Fuel Calculator](docs/screenshots/fuel.png)

## Features & Notes

- **Bilingual & Theme-Ready:** Both apps support Arabic (RTL), English, and light/dark mode.
- **Fleet Admin Dashboard:** Runs completely locally in your browser using **IndexedDB** with seeded demo records (no Google Sheets / Apps Script backend connected). Includes driver evaluations, distance alerts, expiring documents, maintenance requests, analytics, and trip reviews.
- **Fuel Calculator PWA:** Runs client-side with **OpenStreetMap / OSRM / Photon / Nominatim** routing and geocoding. Supports one-way/round-trip routes, multiple fuel types (80 / 92 / 95 / Diesel / CNG), vehicle consumption profiles, and highway tolls.
  - *Note:* Short Google Maps links (`maps.app.goo.gl/…`) require a server-side redirect resolver; paste full map URLs or search directly in this static demo.

## Local Preview

```bash
python3 -m http.server 8000
# Open http://localhost:8000
```
