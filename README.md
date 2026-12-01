# Ardan Kani: Portfolio

Personal portfolio website of **Ardan Kani**, an Energy Systems Engineering student at Yaşar University (Izmir, Türkiye), focused on renewable energy and wind power.

**Live site:** https://ardankani.github.io

## What is on the site

A single-page portfolio with these sections:

- **About**: background in renewable energy and wind turbine work, and the tools used (MATLAB, PVsyst, EES)
- **Education**: B.Sc. at Yaşar University, high school, and a TMMOB seminar on the 8th Izmir Wind Symposium
- **Experience**: summer 2026 training department internship at Nordex Enerji A.Ş. (Çiğli, Izmir)
- **Projects**: course and capstone work, listed below
- **Skills**: energy topics, software and programming, professional skills
- **Contact**: email, GitHub, LinkedIn and location links

### Featured projects

| Project | Tools |
|---|---|
| Smart Building Energy Management System with Predictive HVAC Control (senior capstone, in progress) | HVAC, predictive control |
| Design of a Residential Air-Source Heat Pump: 10 kW R-290 air-to-water unit for Istanbul conditions, with cycle modeling, heat exchanger sizing and COP analysis | EES |
| Wind Energy Systems Power Generation Analysis: power output, Weibull parameters and capacity factors for small wind turbines from hourly wind data | MATLAB |
| Feedback Control System Optimization: lead compensator to improve settling time and overshoot | MATLAB, Simulink |
| Solar and PV Projects: f-chart solar thermal coverage and a grid-connected rooftop PV design | PVsyst |
| Optimization Projects: microgrid dispatch with PV, battery, generator and grid, as a nonlinear program and a mixed-integer linear program | MATLAB |

## How it is built

The whole site is one static file, so there is no build step, no framework and no backend.

```
ArdanKani.github.io/
├── index.html   # markup, styles, the small script and the embedded portrait image
└── README.md
```

- Plain HTML and CSS with a few lines of JavaScript (mobile menu, footer year)
- Responsive layout with a collapsible menu on small screens
- Animated wind-turbine graphics in SVG, which are switched off for visitors who prefer reduced motion
- Fonts: Chakra Petch and IBM Plex Sans from Google Fonts
- Hosted with GitHub Pages from the `main` branch

## Run locally

```bash
git clone https://github.com/ArdanKani/ArdanKani.github.io.git
cd ArdanKani.github.io
open index.html        # macOS; on Windows use: start index.html
```

## Related projects

- [ConvertLab](https://github.com/ArdanKani/convertlab): unit converter for engineers with a wind turbine power calculator ([live demo](https://ardankani.github.io/convertlab/))

## Contact

Use the contact section on the live site: https://ardankani.github.io
