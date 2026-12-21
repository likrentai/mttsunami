# Manila Trench tsunami: what if?

A scenario study of four coastal cities and a higher sea. Choose an earthquake on the Manila Trench and a sea level, follow the wave across the South China Sea, and watch it come ashore in Hong Kong, Macau, Da Nang or Hoi An.

- **Simulation:** https://likrentai.github.io/mttsunami/
- **Scenario study:** https://likrentai.github.io/mttsunami/scenario-study.html

**This is a what-if for learning, not a forecast and not a hazard map.** The earthquakes are invented and the model is simplified. Do not use it for decisions about safety, property or insurance. In a real emergency, follow your local authorities.

## What the simulations show

All for a magnitude 9.0 earthquake along the whole trench.

- **Sea level rise matters on land, not at sea.** In the Macau window 0.5 m of rise floods 1.9 times as much land as today, 1 m floods 3.9 times as much (0.78, 1.45 and 3.02 km2). In the open sea the wave barely changes.
- **In Hoi An the sea itself becomes the bigger threat.** With 1 m of rise, 31% of the land in the window is under the sea before any wave, without protection; with 2 m it is 57%.
- **The first wave is not the worst one in Vietnam.** In Da Nang the most land is under water 6.7 hours after the earthquake, more than three hours after the first water on land. In Macau and Hong Kong the flood peaks early, after a little over four hours.
- **The same tsunami arrives differently.** Off Coloane the sea rises by up to 46 cm per minute, in the middle of Victoria Harbour by at most 5 cm per minute.

## How it compares with published research

Arrival times, the small effect of magnitude 8.0 to 8.5 earthquakes and the direction of the sea level effect agree with published studies. The flooded area does not agree with all of them, and they do not agree with each other: for a magnitude 9 in Macau today, this study floods about 0.6 km2, Wang and Liu (2021) 0.7 km2, while Li et al. (2018) find more than 2 m of water over much of the city. Notebook 07 changes one assumption at a time to show why. Read the areas as the low end of a wide range.

## How it is built

| Notebook | What it does |
|---|---|
| 00feasibilitycheck | Tests the idea: sea floor, trench line, one quick magnitude 9.0 wave, Macau's ground and buildings. |
| 01oceanscenarios | Builds the ten earthquakes (Okada 1985) and runs them across the South China Sea (linear shallow-water model, about 4 km cells). |
| 02citydata | Gathers fine sea floor, bare ground and buildings for the four cities. |
| 03buildingheights | Fills missing building heights and flags the estimates. |
| 04cityflood | Brings the waves ashore at four sea levels (nonlinear shallow-water model, 240 m to 30 m cells). |
| 05webdata | Packs the results into small files for the page. |
| 06seamap | Draws the sea floor and coast for the sea view. |
| 07literaturecheck | Changes one assumption at a time to explain the gap to published studies. |
| 08scenariostudy | Draws the charts in the scenario study. |

The page (docs/index.html) uses deck.gl 9.4.1. Nothing is calculated in the browser: it plays back the results in docs/data. Foam, spray and the way water parts around buildings are drawn for effect.

To run the notebooks: create a Python 3 virtual environment, `pip install -r requirements.txt`, and run them in order. The inputs are downloaded by the notebooks and are not in this repository, nor are the full model results (about 250 MB for the sea and several hundred MB in all). 01 takes about 16 minutes and 04 about 1 hour 45 minutes on a 12-thread desktop PC. To view the pages locally, run `python -m http.server 8000` inside docs and open http://localhost:8000/.

## Limits

Earthquakes slip evenly, the sea stands at its mean level (no tide or storm), sea walls and drains are missing, the water depth around the Macau Peninsula is assumed (2 m), and the runs stop after eight hours. The full list is in the scenario study.

## Data and credits

- **Sea floor:** Global Multi-Resolution Topography (GMRT), Ryan et al. 2009.
- **Ground:** DeltaDTM, Pronk et al. 2024 (CC BY 4.0).
- **Buildings:** Overture Maps Foundation (ODbL, includes OpenStreetMap).
- **Building heights where not mapped:** GHS-BUILT-H 2018, Joint Research Centre, Pesaresi and Politis 2023.
- **Trench line:** PB2002 plate boundaries, Bird 2003.
- **Earthquake sizes, uplift, roughness:** Strasser et al. 2010; Okada 1985; Kotani et al. 1998.
- **Published studies compared:** Li et al. 2018; Wang and Liu 2021; Zhu et al. 2024; Nguyen Hong Phuong 2013; Hong Kong Observatory; Seeger and Minderhoud 2026. Links are in the scenario study.

This is an independent project, not affiliated with or endorsed by any of the sources.

## Licence

Code (notebooks and the HTML pages): MIT, see LICENSE. The processed data in docs/data are derived from the sources above and remain under their terms (building data under the ODbL). Fonts in docs/fonts (Bricolage Grotesque, Newsreader): SIL Open Font License.

Lik Ren Tai, December 2026
