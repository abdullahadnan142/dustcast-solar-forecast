# DustCast: Dust-Aware Next-Day Solar Forecasting

Dust storms cut solar output in Saudi Arabia, and standard forecasts miss them. DustCast predicts tomorrow's sunlight for the Sakaka PV plant (Al Jouf) using weather data plus dust forecasts, and flags likely dust-driven shortfalls a day ahead.

**Veritas AI International High School Hackathon 2026, AI + Climate track.** Awarded an Excellence Award. Submitted 15 Nov 2026.

[Demo video](https://youtu.be/29Uc7WgJSV4?si=TgQwWTioD6I_h9D6) · [Open in Colab](https://colab.research.google.com/github/abdullahadnan142/dustcast-solar-forecast/blob/main/dustcast.ipynb)

## How it works
- Daily solar and weather data from NASA POWER, plus dust (aerosol) data from CAMS via Open-Meteo, for Sakaka (29.97°N, 40.20°E).
- Trained on Aug 2022 – Sep 2025 and tested on the following year (Sep 2025 – Sep 2026). The split is by date, never shuffled.
- Compared a "tomorrow = today" baseline against linear and boosting models, with and without dust information.
- A Gradio demo turns the forecast into an operator view with a dust alert and a rough MWh and dollar estimate.

## Results (test year)
| Model | Avg. error (kWh/m²/day) | Error on dust days |
|---|---|---|
| Baseline (tomorrow = today) | 0.435 | 0.648 |
| Linear + today's dust | 0.379 | n/a |
| **Linear + dust forecast (best)** | **0.311** | **0.420** |

29% less error overall and 35% less on dust days. Over-forecast days on dust days fell from 7 to 3.

## Limitations
- The best model uses archived dust forecasts that are stitched from short-range CAMS runs, so its result is a best case.
- NASA's solar estimates may partly use modelled aerosols.
- MWh and dollar figures are rough estimates.

## Run it
Open the notebook in Colab and run all cells. No API keys needed; data downloads live.

## Credits
Built by Muhammad Abdullah Adnan and Syed Muhammad Faiq Gilani
- Solar and weather data: NASA Langley Research Center POWER Project, funded through the NASA Earth Science Division. Accessed Nov 2026.
- Dust data: CAMS (Copernicus Atmosphere Monitoring Service), served by [Open-Meteo.com](https://open-meteo.com/) under CC BY 4.0. Contains modified Copernicus Atmosphere Monitoring Service information.
- Open-Meteo's free API is for non-commercial use.
