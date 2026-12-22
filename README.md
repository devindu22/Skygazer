# Skygazer

<img width="192" height="192" alt="icon-192" src="https://github.com/user-attachments/assets/c0ca5ca8-381f-42d5-b3c4-9c482483a99f" />


**Skygazer** is an offline-first, zero-dependency Augmented Reality (AR) star finder and planetarium Progressive Web App (PWA). Point your phone or tablet at the night sky to identify stars, constellations, the Sun, Moon, and bright planets in real time—or explore the celestial sphere manually from any desktop or sensorless device.

---

## Table of Contents

- [User Guide](#user-guide)
  - [Getting Started & Modes](#getting-started--modes)
  - [Toolbar Controls](#toolbar-controls)
  - [Object Identification & Target Finder](#object-identification--target-finder)
  - [Controls, Gestures & Shortcuts](#controls-gestures--shortcuts)
  - [Calibration & Best Practices](#calibration--best-practices)
- [Technical Documentation](#technical-documentation)
  - [Project Structure](#project-structure)
  - [Astronomical Engine & Celestial Catalog](#astronomical-engine--celestial-catalog)
  - [3D-to-2D Projection & Sensor Fusion](#3d-to-2d-projection--sensor-fusion)
  - [State Persistence & Offline Caching](#state-persistence--offline-caching)
  - [Browser APIs Used](#browser-apis-used)
- [Installation & Deployment](#installation--deployment)

---

## User Guide

### Getting Started & Modes

When launching Skygazer, choose between two viewing modes:
1. **Start looking up (Sensor AR Mode):** Requests motion/orientation sensor permissions (including iOS `DeviceOrientationEvent.requestPermission()`) and GPS coordinates so the sky map moves naturally as you point your device around the sky.
2. **Explore without sensors (Manual Mode):** Lets you pan and zoom across the sky using touch drag or mouse input—ideal for laptops, desktops, or indoor planning.

> **Note:** Your latitude and longitude are required to calculate accurate local star positions. Coordinates are stored strictly on your device and can be set via GPS or entered manually at any time.

---

### Toolbar Controls

The floating glass toolbar at the top of the screen provides seven quick toggles:

| Button | Feature | Description |
| :--- | :--- | :--- |
| **Find** | Object Search & Pointer | Browse Solar System bodies, bright stars (`< 1.9` mag), and all 26 constellations with live *Above horizon* / *Below horizon* status. |
| **Lines** | Constellation Lines | Show or hide stick-figure connecting lines between constellation stars. |
| **Labels** | Star & Constellation Names | Toggle text labels for constellations and bright stars (`< 2.4` mag). |
| **Camera** | Live AR Backdrop | Composites the star chart over your device's rear-facing camera (`environment`) with adaptive brightness dimming. |
| **Night Mode** | Red-Light Preservation | Shifts the entire interface, sky gradient, star colors, and camera feed into a deep red spectrum to preserve dark-adapted night vision. |
| **Time** | Time-Travel Slider | Shift time forward or backward by up to **±12 hours** (`-720` to `+720` minutes in 10-minute steps) to preview tonight's sky or check when planets rise and set. |
| **Location** | Observer Coordinates | Update your position via device GPS or enter custom **Latitude** and **Longitude** values. |

---

### Object Identification & Target Finder

- **Center Crosshair HUD:** Aim the center reticle at any celestial body (within `6° / zoom`) to open the bottom info card displaying:
  - **Object Name & Classification:** Star (with parent constellation and apparent magnitude), Planet, Moon (with live `%` illumination), or Sun (with a direct-viewing safety reminder).
  - **Local Sky Coordinates:** Real-time **Altitude** (`°` above/below horizon) and **Azimuth Bearing** (`°` plus 8-point cardinal direction: `N`, `NE`, `E`, `SE`, `S`, `SW`, `W`, `NW`).
- **Directional Target Guide:** Selecting any body from the **Find** menu locks onto it:
  - If the object is **off-screen**, a directional arrow orbits the edge of the screen pointing toward it alongside its angular distance (`° away`) and whether it is currently below the horizon.
  - Once **in view**, a pulsing target ring highlights the object directly on the sky canvas.

---

### Controls, Gestures & Shortcuts

| Mode / Context | Action | Input |
| :--- | :--- | :--- |
| **Sensor Mode** | Aim view | Point device toward any part of the sky |
| **Manual Mode** | Pan sky (`yaw` / `pitch`) | Click + drag or single-finger touch drag |
| **All Modes** | Zoom (`0.5×` – `6×`) | Two-finger pinch or mouse scroll wheel |
| **Keyboard** | Toggle Red Night Mode | `N` |
| **Keyboard** | Close active bottom sheet | `Esc` |

---

### Calibration & Best Practices

- **HTTPS Requirement:** Mobile browsers require a secure `HTTPS` connection (or `localhost`) to grant access to GPS, camera, and gyroscope/compass sensors.
- **Compass Calibration:** If alignment drifts, hold your phone upright and move it smoothly in a **figure-8** motion to recalibrate the magnetometer.
- **Avoid Magnetic Interference:** Keep your device away from magnetic mounts, speakers, and heavy metal cases while stargazing.

---

## Technical Documentation

### Project Structure

```text
├── index.html              # Complete single-file app: styles, celestial catalogs, orbital math, sensor fusion & Canvas renderer
├── manifest.webmanifest    # PWA metadata (fullscreen display, dark theme, education/utilities categories, maskable icons)
├── sw.js                   # Service worker (skygazer-v1) for offline app-shell & runtime caching
├── icons/
│   ├── icon-192.png        # 192×192 maskable PWA icon
│   ├── icon-512.png        # 512×512 maskable PWA icon
│   └── apple-touch-icon.png# iOS Home Screen touch icon
└── README.md               # User and technical documentation

```
Astronomical Engine & Celestial Catalog

All astronomical calculations run locally in real time without external ephemeris APIs:

Star & Constellation Catalogs (ST, CN):
Stars (ST): Embedded catalog of 100+ prominent naked-eye stars (from Sirius at -1.46 mag to 4.3 mag) storing J2000 Right Ascension (ra in degrees), Declination (dec in degrees), apparent magnitude (m), and spectral color tints (TINT for red/orange giants like Betelgeuse, Antares, Aldebaran, Arcturus and blue-white stars like Rigel, Vega, Spica, Sirius).
Constellations (CN): 26 constellation polyline definitions mapped by star index, computing spherical centroids for label placement and target tracking.
Keplerian Solar System Ephemeris (EL, orb, equ, solar):
Computes heliocentric and geocentric positions for the Sun, Moon, Mercury, Venus, Mars, Jupiter, and Saturn from J2000 orbital elements (N, i, w, a, e, M and their daily rates).
Solves Kepler's equation iteratively (6 Newton-Raphson iterations for eccentric anomaly $E$), transforms ecliptic coordinates into equatorial Right Ascension and Declination (equ()), and computes lunar phase illumination (lit%) from the Sun–Moon elongation angle.
Horizontal Coordinate Conversion (altaz):
Converts Julian Date (jd(t)) and observer longitude into Local Sidereal Time (Ls), then projects equatorial coordinates (RA, Dec) onto the observer's local horizon frame (Altitude, Azimuth) at latitude lat.
3D-to-2D Projection & Sensor Fusion
Sensor Orientation (onOri, basis):
Listens to deviceorientationabsolute (preferred when available) with fallback to deviceorientation and iOS webkitCompassHeading magnetic offset alignment.
Converts Euler angles $(\alpha, \beta, \gamma)$ into an orthonormal 3D camera basis [Rr, Ru, Rf] (Right, Up, Forward), compensates for screen orientation angle (0°, 90°, 180°, 270°), and applies exponential low-pass smoothing (k = 0.3) to eliminate jitter.
Gnomonic Perspective Renderer (frame, pj):
Renders at up to 2× devicePixelRatio on a full-viewport <canvas> using perspective division ($x' = W/2 + F \cdot x/z$, $y' = H/2 - F \cdot y/z$) with focal length $F$ derived from a 38° / zoom half-FOV.
Draws a ground mask below 0° altitude, a continuous horizon ring with 8 cardinal markers, constellation polylines, radial-gradient planet glows, magnitude-scaled stars, and HUD reticles.
State Persistence & Offline Caching
localStorage (sky1): Persists user preferences and last known coordinates across sessions:
````
{
  "lat": 6.71,
  "lon": 79.90,
  "night": 0,
  "showL": 1,
  "showT": 1
}
````

Service Worker (sw.js — skygazer-v1):
Pre-caches ./, ./index.html, ./manifest.webmanifest, and icon assets during install.
Uses a cache-first with network fallback and runtime cache population strategy for GET requests, falling back to ./index.html when offline.
Browser APIs Used
DeviceOrientation API (deviceorientationabsolute / deviceorientation / webkitCompassHeading) — Compass heading and device tilt tracking.
Geolocation API (navigator.geolocation) — Automatic observer latitude and longitude lookup.
MediaDevices API (navigator.mediaDevices.getUserMedia) — Rear-camera video stream for AR sky overlay.
HTML5 Canvas 2D API — Hardware-accelerated real-time celestial rendering.
Service Worker & Cache API — Complete offline support after initial load.
Web Storage API (localStorage) & Vibration API — Settings persistence and subtle button haptics.
Installation & Deployment
Local Testing

Serve the folder over localhost (required for service workers and sensor APIs):

python3 -m http.server 8000

Open http://localhost:8000 in your browser.

Deploying & Installing on Mobile
Upload the folder to any HTTPS static host (GitHub Pages, Netlify Drop, Cloudflare Pages, or Vercel).
Open the deployed site once while online so the service worker caches all assets.
Install to your home screen:
iOS / iPadOS (Safari): Tap Share → Add to Home Screen.
Android (Chrome): Open the browser menu (⋮) → Install app or Add to Home screen.
