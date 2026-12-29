<div align="center">

# ✈️ High-Altitude Takeoff Calculator

**Density altitude, takeoff distance and weight & balance in a single HTML file.**

![HTML](https://img.shields.io/badge/HTML-single%20file-e34f26)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e)
![Languages](https://img.shields.io/badge/languages-EN%20%7C%20FR%20%7C%20DE%20%7C%20ES-1d5fa8)
![Status](https://img.shields.io/badge/status-not%20certified-b3261e)

</div>

> [!WARNING]
> This is a planning aid for education only. It does **not** replace the approved flight manual (POH/AFM). The pilot in command remains responsible for every flight decision.

## ✨ Features

- 🧭 **Units:** QNH in hPa or inHg
- 🌡️ **Atmosphere:** pressure altitude, density altitude (including humidity) and ISA deviation
- 💨 **Wind:** headwind and crosswind components from wind direction, speed and runway heading
- 🛫 **Takeoff:** estimated ground roll and distance to 15 m (50 ft), compared with runway length
- ⚖️ **Weight & balance:** takeoff weight and centre of gravity check
- 🛩️ **Presets:** Cessna 150M, 170B, 172N and 172S
- 📋 **Rules of thumb:** correction factors based on UK CAA guidance
- 🌍 **Four languages:** switch at any time without losing your entries
- 🌓 **Light and dark mode**, responsive on mobile

## 🚀 Quick start

1. Download `decollage-multilingue.html`.
2. Open it in any modern web browser.
3. Select your language and aircraft type.
4. Replace the preset values with data from your flight manual and weighing report.

No installation, build step or dependencies. It works offline.

## 🧮 How it works

| Value | Method |
|---|---|
| Pressure altitude | `elevation + 145366 × (1 − (QNH / 1013.25)^0.190284)` |
| ISA temperature | `15 − 1.98 × PA / 1000` |
| Vapour pressure (hPa) | `e = 6.112 × exp(17.62 × Td / (243.12 + Td))` |
| Virtual temperature (K) | `Tv = (OAT + 273.15) / (1 − 0.378 × e / p)` |
| Density altitude | `PA + 118.8 × (Tv − 273.15 − ISA)` |
| Takeoff distance | Scaled by weight², air density, engine power loss, wind, slope and surface |
| Fuel weight | 0.72 kg/L (AVGAS) |

## ⚠️ Limitations

- Distances are approximations, not certified performance data.
- The humidity effect on engine power is only approximated.
- Climb performance is not calculated.
- Some preset values come from secondary sources or are unverified, especially CG limits, arms and fuel capacity.
- Empty weight and arm differ for every individual aircraft.
- CG limits for the Cessna 170B must be entered manually.

## 🤝 Contributing

Issues and pull requests are welcome. For changes to aircraft data, please cite the manual and model year.
