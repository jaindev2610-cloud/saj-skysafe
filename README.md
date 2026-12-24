# SAJ SkySafe — Drone Flight Safety System

A lightweight pre-flight drone safety web app for India featuring an interactive estimated Red/Yellow/Green airspace zone map, live weather checks via Open-Meteo, and a flight log dashboard with CSV export.

**[Live Demo](https://jaindev2610-cloud.github.io/saj-skysafe/)** · **[GitHub Repository](https://github.com/jaindev2610-cloud/saj-skysafe)**

---

## Features

- **Interactive Airspace Zone Map:** Built with Leaflet.js, displaying estimated **Red (0–5 km)** and **Yellow (5–12 km)** buffer circles around major Indian airports and restricted zones alongside **Green** open zones.
- **Location Search & Browser GPS:** Search places using Open-Meteo geocoding or detect your current coordinates directly via browser geolocation, with automatic zone dropdown selection.
- **Live Weather Safety Check:** Fetches real-time weather data from the Open-Meteo API and evaluates **wind speed**, **wind gusts**, and **precipitation** limits for pre-flight awareness.
- **DGCA Digital Sky Reference:** Includes a direct link to the official DGCA Digital Sky map so pilots can cross-check authorized flight zones before taking off.
- **Flight Log Dashboard & CSV Export:** Track logged flight entries in a built-in dashboard and export records as a `.csv` file.
- **Zero-Setup Static Hosting:** Runs entirely from a single `index.html` file hosted on GitHub Pages, with Open Graph (`og:`) meta tags for clean link previews on WhatsApp and LinkedIn.

## Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript (Vanilla)
- **Mapping:** Leaflet.js (v1.9.4)
- **Geocoding & Weather Data:** Open-Meteo API
- **Deployment:** GitHub Pages

## Project Structure

```text
saj-skysafe/
├── index.html   # Complete web app (UI, map logic, weather check, flight log dashboard)
└── README.md    # Project documentation
```

## How to Use

1. Open the [live website](https://jaindev2610-cloud.github.io/saj-skysafe/) in any modern browser.
2. Search for your flying location or click the GPS button to use your current location.
3. Review the estimated airspace zone shown on the map and the corresponding live weather readings.
4. Cross-verify official permissions on the **DGCA Digital Sky** portal before flying.
5. Record your flights in the **Flight Log Dashboard** and export the log as CSV whenever needed.

## Important Disclaimer

The Red, Yellow, and Green airspace circles shown in SAJ SkySafe are **estimated visual approximations** intended for educational and preliminary pre-flight awareness only. They do **not** represent official airspace boundaries or flight clearance. Always check the official **DGCA Digital Sky** platform and comply with applicable aviation regulations before operating a drone in India.

## Author

**Dev Jain**  
B.Tech Aerospace Engineering Student, IIMT University  
GitHub: [@jaindev2610-cloud](https://github.com/jaindev2610-cloud)
