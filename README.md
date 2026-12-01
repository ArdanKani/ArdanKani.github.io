# Ardan Kani: Portfolio

Personal portfolio website of **Ardan Kani**, an Energy Systems Engineering student at Yaşar University (Izmir, Türkiye), focused on renewable energy and wind power.

**Live site:** https://ardankani.github.io

## What is on the site

A single-page portfolio with these sections:

- **About**: background in renewable energy and wind turbine work, and the tools used (MATLAB, PVsyst, EES)
- **Education**: B.Sc. at Yaşar University, high school, and a TMMOB seminar on the 8th Izmir Wind Symposium
- **Experience**: summer 2026 training department internship at Nordex Enerji A.Ş. (Çiğli, Izmir)
- **Projects**: six project cards with images, listed below
- **Skills**: energy topics, software and programming, professional skills, languages
- **Contact**: email, GitHub, LinkedIn and location links

### Projects

| Project | Tools |
|---|---|
| Generative AI and MCP Projects: an MCP server for Izmir open city data (with a teammate), a Jupyter Notebook MCP integration, and the apps ReelDiary and ConvertLab built with Claude Code | MCP, Generative AI, Claude Code |
| Design of a Residential Air-Source Heat Pump (ENGR 4132): 10 kW R-290 air-to-water unit for Istanbul conditions, with cycle modeling, heat exchanger sizing and COP analysis | EES, R-290, COP analysis |
| Wind Energy Systems Power Generation Analysis (ESE 3260): average power, Weibull parameters and capacity factors for small wind turbines from hourly wind data | MATLAB, Weibull, capacity factor |
| Single-Phase PV Inverter in Simulink (ESE 3510): H-bridge with IGBT switches, sine-triangle PWM and an LC filter, compared at different modulation indices | Simulink, H-bridge, PWM |
| Solar and PV Projects: f-chart solar thermal coverage and a grid-connected rooftop PV design | f-chart, PVsyst, solar thermal |
| Optimization Projects: microgrid dispatch with PV, battery, generator and grid, as a nonlinear program and a mixed-integer linear program | MATLAB, NLP, MILP |

Most cards include two images that open in a larger view. The Generative AI card also links to the related repositories below.

## How it is built

The whole site is one static file, so there is no build step, no framework and no backend.

```
ArdanKani.github.io/
├── index.html   # markup, styles, the small script and all embedded images
└── README.md
```

- Plain HTML and CSS with a few lines of JavaScript (mobile menu, image viewer, footer year)
- Project images are embedded in the file, so there is no separate image folder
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
- [ReelDiary](https://github.com/ArdanKani/ReelDiary-app): iOS movie diary app with a web demo
- [Izmir Open Data MCP](https://github.com/batuoncel/izmir-mcp): MCP server for Izmir open city data, built with a teammate

## Contact

Email, GitHub and LinkedIn links are in the contact section of the live site: https://ardankani.github.io
