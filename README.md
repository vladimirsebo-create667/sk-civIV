# SK-CIV — Slovakia as a data product

An interactive hex map of Slovakia built from public data: **1,141 hexes (~7 km), 79 districts, 170 settlements, 24 analytical lenses.** One self-contained HTML file, ~160 KB, zero dependencies. Open index.html in any browser — no server, no build step.

Inspired by Andrej Karpathy's Civilization-style map of the US. Built with **Qwen (Alibaba)**.

![pipeline](docs/pipeline.png)

## What is real, and what is not

Every layer in the UI is labelled real or estimated. That distinction is the point of the project.

**Real (verified)**

| Layer | Source | Year |
|---|---|---|
| Average gross monthly wage, 79 districts | Statistical Office of the SR, np3110rr | 2025 |
| Population by district (5,409,407) | Statistical Office of the SR | 2025 |
| Seniors 65+ (1,042,612) / children 0-14 (841,801) | Statistical Office of the SR | 2025 |
| Regional GDP (EUR 130,207 mil) | Statistical Office of the SR, DATAcube | 2024 |
| Religion, ethnicity | Census 2021 (SODB) | 2021 |
| Registered unemployment | UPSVaR | 10/2026 |
| Land cover | ESA WorldCover, 10 m | 2021 |
| Elevation | SRTM via AWS Terrarium tiles | - |
| District polygons | geoBoundaries gbOpen | - |
| Power plants, airports, UNESCO, national parks, garrisons | public registers | mixed |

**Estimated (labelled in the interface)**

- Hex / district GDP - a proxy: population x regional GDP per capita, weighted by real district wages, calibrated so totals reproduce official regional GDP.
- District population change 2021-2025 - modelled from real regional annual changes.
- Hazard layers (flood, landslide, drought) - simplified zones + terrain, **not a hazard model**.
- Minority share, tertiary education, sector mix, engineer share.

**This is a prototype, not a production risk model.**

## Method

1. A ~7 km pointy-top hex grid is generated over the national outline.
2. Each hex is assigned to a district by **largest area overlap** against real administrative polygons.
3. Population is distributed within districts using land-cover and elevation weights, then scaled so district totals match official figures exactly.
4. District GDP per capita is derived from regional GDP per capita weighted by real district wages, calibrated to official regional GDP.
5. Everything is packed into one HTML file (gzip + base64 payload, vanilla JS canvas).

## Run it

Download index.html and open it. That is all. Or serve locally with: python3 -m http.server 8000

## Deploy to GitHub Pages

1. Push this repository.
2. Settings -> Pages -> Source: Deploy from a branch -> main / root.
3. The map is live at https://USERNAME.github.io/REPO/

## Licence

- **Code:** MIT - see LICENSE.
- **Data:** each source keeps its own licence - see DATA_SOURCES.md. Attribution is required for geoBoundaries, ESA WorldCover and the Statistical Office of the SR.

## Author

Vladimír Šebo - vladimir.sebo@gmail.com - https://linkedin.com/in/vladimirsebo