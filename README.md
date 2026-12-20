# [GeoPing](https://dunkyoreo.github.io/GeoPing/)
### Global Weather Reconnaissance

GeoPing started as a globe you could drag and pin. Now it's a **field-ops game board for the whole planet**: a live 3D Earth with day/night, weather layers, a watchlist of targets, challenges to earn XP, and a "guess the temperature" contract mode. All in **one HTML file**. Open it and play.

## 🎯 What You Can Do
 
| | Feature | What it does |
|---|---|---|
| 🌐 | **Living globe** | Real terrain and borders, a live day/night terminator, atmosphere glow, inertia drag, pinch and wheel zoom |
| 📍 | **Scout anywhere** | Click any point for a full dossier: temperature, feels-like, wind, humidity, pressure, UV, cloud, precip |
| 📈 | **24h and 7-day intel** | Hourly chart, weekly outlook, daylight bar, and a weather "mood" animation (rain, snow, storm, fog, stars) |
| ⚠️ | **Threat meter** | Every location is rated Benign → Extreme at a glance |
| 🗂️ | **Watchlist** | Mark up to 6 targets, refreshed in one go and saved between visits |
| 🎲 | **Blind Contract** | Guess the temperature at a hidden random spot. Closer guesses earn more XP; blow it and you get a "BLOWN COVER" |
| 🪂 | **Random Drop** | Parachute onto a random piece of land |
| 🔄 | **Antipode** | Jump to the exact opposite side of the Earth |
| ☀️ | **Follow the Sun** | Ride along the sunrise line |
| 🏆 | **16 challenges + mastery levels** | Earn XP, level up, unlock bragging rights |
| 🌡️ | **Global extremes** | Hottest, coldest, windiest and wettest spots on Earth right now. Tap one to scout it |
| 🗺️ | **5 data layers** | Standard · Temperature · Wind · Precipitation · Cloud |
 
Plus: city search, **Locate me**, °C/°F toggle, **shareable links** (`#@lat,lon`), optional sound effects (off by default), reduced-motion support, and a layout that works on phones with bottom sheets.
 
## 🎨 Three Themes
 
Inspired by stealth-game briefing menus. The look is all original, with no logos or borrowed IP.
 
| Theme | Vibe |
|---|---|
| **BRIEFING** | Charcoal and signal red: the classic mission-select mood |
| **DOSSIER** | Warm paper and ink: a case file on your desk |
| **INSTINCT** | Black and gold: everything glows with intent |
 
Switch themes any time with **`T`** and the globe recolours to match.
 
## ⌨️ Controls
 
| Key | Action | Key | Action |
|---|---|---|---|
| `/` | Search | `1`–`5` | Switch layer |
| `M` | Mark / unmark target | `A` | Antipode |
| `D` | Random drop | `R` | Blind contract |
| `T` | Cycle theme | `O` | Toggle auto-orbit |
| `U` | Switch °C / °F | `+` `-` | Zoom |
| `Esc` | Close dossier | **Drag** | Rotate the globe |
 
**Click** scouts a point. On touch devices, drag to rotate, pinch to zoom, tap to scout.

## 🧠 Under the Hood
 
- **Engine:** Three.js with custom GLSL shaders for the globe (land/ocean mask, data overlay, day/night, terminator, rim light) and the atmosphere
- **Controls:** hand-written yaw/pitch drag with inertia, pinch and wheel zoom, and an eased `flyTo`. There's no OrbitControls dependency
- **Terrain:** `world-atlas` TopoJSON decoded by hand into a land mask, with coastlines and borders split by how often each arc is shared
- **Layers:** a 20° grid of 162 sample points, smooth-interpolated into a texture and cached for 45 minutes
- **Day/night:** a low-precision solar-position calculation, so the terminator is real
- **Themes:** CSS variables, with the globe palette read from CSS so it stays in sync
- **State:** watchlist, XP, theme and settings persist in `localStorage`
- **Mobile:** panels turn into bottom sheets, and the camera re-centres the globe above the open sheet
 
## 📡 Data & Credits
 
- Weather and geocoding: [Open-Meteo](https://open-meteo.com/)
- Reverse geocoding: [BigDataCloud](https://www.bigdatacloud.com/)
- Country geometry: [world-atlas](https://github.com/topojson/world-atlas) (Natural Earth)
- 3D: [Three.js](https://threejs.org/)
- Fonts: Barlow and Barlow Condensed (Google Fonts)
