## Hajar Filahi, PhD — Climate & Weather Data Scientist

**Climate specialist at Météo-France** · PhD in climate change & energy systems (**École Polytechnique / EDF R&D**) · Engineer in weather & atmospheric modelling

I turn raw climate simulations into **reliable, high-resolution climate data**, and I turn climate data into **decisions for the energy sector**.

`5+ years in climate & energy data` · `3 first-author peer-reviewed papers (incl. Scientific Reports)` · `operational datasets for national climate services` · `40+ partner European project`

---

### 🏔️ Now — Météo-France (since 2024)

**I design and run the full production chain for high-resolution climate projections over French mountain regions.** The data from this chain are delivered to national and European climate services.

- **End-to-end EURO-CORDEX post-processing chain.**
  - Raw regional simulations → outlier detection → statistical downscaling → bias correction (**CDF-t**, **quantile mapping**) → validation and outlier control → **daily-to-hourly disaggregation** for every available atmospheric variable.
- **Technical lead on climate data for the LIFE Pyrenees project**, a cross-border European project with **40+ international partners**.
  - High-resolution projections for the Pyrenees.
  - Climate indicators built to each partner's needs.
  - Snowpack simulations with **SURFEX-Crocus** (in preparation).
- **SOCLE**: contributor to the new national high-resolution climate projections for France, based on CMIP6 and EURO-CORDEX.
- **DRIAS-Eau**: produced the **hydrological climate-change indicators** published on the national platform (river flows, soil wetness index SWI, snow water equivalent…) for water, agriculture and energy stakeholders.

### ⚡ Before — PhD at EDF R&D & École Polytechnique (2021–2024)

**How will climate change stress the French and European power system?** I built a complete climate → energy modelling chain to answer this question:

1. **Choosing the right climate models.** I developed a two-step method to select 10 representative models out of 29 CMIP6 models.
   - **Ward hierarchical clustering** of future warming patterns.
   - Then **skill scores against ERA5** (bias, spatial correlation, annual-cycle RMSE, variability ratio).
   - The subset keeps the **full range of future warming** while cutting the mean bias by **0.5 °C**. This sub-selection was also used in EDF's in-house climate service.
2. **Producing usable data**: bias-corrected and downscaled projections (**CDF-t**, ERA5 grid, 25 km) under **four SSP scenarios**.
3. **Modelling demand**: a weather-driven **GAM electricity-demand model** for France (MAE 1.6 % on independent years), plus the role of **weather regimes** (NAO±, Atlantic Ridge, Scandinavian Blocking) in demand variability.
4. **Key finding: warmer winters do not mean an easier grid.**
   - Average winter demand drops by up to **−12 %** by 2085.
   - But the **extra demand during cold waves grows from 18 GW to 23 GW by 2050**.
   - The chance of reaching the stress level of the February 2012 cold wave rises from **20 % to over 70 %** (SSP3-7.0).
   - Heating needs also **fragment** into shorter, more frequent episodes, which calls for more short-term flexibility.

Before the PhD (EDF R&D, 2020), I calibrated weather-driven **regional electricity-demand forecasting models** and built the thermo-sensitivity parameters for France.

### 🤖 Next — machine learning for weather, climate & energy

I am bringing ML into the problems I know best, always benchmarked against strong physical and statistical baselines.

| Project | Highlights | Status |
|---|---|---|
| [**France electricity load — GAM vs ML**](https://github.com/filahihajar/france-electricity-load-ml) | My thesis GAM rebuilt on **public data** (RTE éCO2mix + ERA5, 2012–2026) and compared with **LightGBM, Random Forest and neural networks** using an honest temporal validation. **MAPE ≈ 1.6 %**. **SHAP** recovers the ~15 °C heating threshold. Calendar breaks are detected automatically. | ✅ |
| [**Weather regimes & the French power system**](https://github.com/filahihajar/weather-regimes-energy) | ERA5 Z500 regimes (48 winters, EOF + k-means) linked to demand, wind and **cold & calm days**. On winters never seen, a **CNN reading the full Z500 map** explains **52 %** of residual-load variations, against 22 % for the regime label and 41 % for a linear model. [Illustrated explanation (PDF)](https://github.com/filahihajar/weather-regimes-energy/blob/main/docs/weather_regimes_energy_explained.pdf) | ✅ |
| **Deep-learning downscaling vs CDF-t** | CNN / U-Net downscaling compared with the operational bias-correction methods I build at Météo-France | 🗓️ |

### 📄 Publications

- **Filahi H.**, Drobinski P., Oueslati B., Claudel S., Laurent M.-H. (2025). *Rising power system strains despite decreasing heating demand in a warming climate.* **Scientific Reports** 15, 12470. [doi](https://doi.org/10.1038/s41598-025-96174-5)
- **Filahi H.**, Omrani H., Drobinski P., Claudel S., Oueslati B. (2025). *Selecting CMIP6 models to assess the impact of climate change on energy need for heating and cooling in Europe.* **Theoretical and Applied Climatology** 156, 126. [doi](https://doi.org/10.1007/s00704-024-05263-4)
- **Filahi H.**, Omrani H., Claudel S., Drobinski P. (2024). *Temporal fragmentation of the energy demand in Europe: impact of climate change on the maneuverability of energy system.* **Climate Services** 34, 100469. [doi](https://doi.org/10.1016/j.cliser.2024.100469)
- PhD thesis (2024): *Regionalized climate projections of consumption in Europe and mainland France*, Institut Polytechnique de Paris.
- Presentations at the **EGU General Assembly** (2023) and **ICEM 2023** (International Conference on Energy & Meteorology, poster).

[Google Scholar](https://scholar.google.com/citations?user=da8BdSIAAAAJ)

### 🧰 Toolbox

**Climate data:** ERA5 · CMIP6 · EURO-CORDEX · NetCDF/GRIB · CDO · xarray · HPC & parallel processing
**Statistics & ML:** CDF-t · quantile mapping · GAM (mgcv) · EOF/PCA · clustering · scikit-learn · LightGBM · PyTorch · SHAP
**Languages:** Python · R · MATLAB · Git

### 📫 Contact

[LinkedIn](https://www.linkedin.com/in/hajar-filahi-436887158/) · [Google Scholar](https://scholar.google.com/citations?user=da8BdSIAAAAJ)
