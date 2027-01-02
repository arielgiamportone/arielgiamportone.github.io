---
title: "MarArg · Argentine marine fisheries landings"
proyecto: mararg_navigating_data
translationKey: "proyecto-mararg"
url: "/en/projects/mararg/"
description: "A data platform for Argentine marine fisheries: official landings since 1989, a vessel catalogue with quotas and satellite activity, a fishing-effort map and 12-month forecasts with their measured error, on an MLOps loop built on free services."
subtitulo: "How much is landed, where, of which species, by which vessels, and how much of it can be anticipated? A 2024 project whose models did not predict, rebuilt as an open platform with official data, measured error and an end-to-end MLOps loop."
indicadores:
  - { v: "1989-2026", e: "official landings, rebuilt from the source (without 2000-2009, which is not published)" }
  - { v: "78", e: "tables from the Undersecretariat of Fisheries read and checked against their total" }
  - { v: "575", e: "vessels in the catalogue: 161 with a 2026 quota, matched with their AIS activity" }
  - { v: "579", e: "vessels from 16 flags fishing on the high seas next to the EEZ in 2025 («Milla 201»)" }
  - { v: "12.5 %", e: "of the 2026 hubbsi hake quota held by vessels with no recorded fishing that year (not a compliance measure)" }
  - { v: "USD 2.2 bn", e: "of fish and seafood exported in 12 months (Dec 2025 – Nov 2026), FOB value according to INDEC" }
  - { v: "22 of 26", e: "series where the model beats the seasonal naive forecast" }
  - { v: "80 %", e: "interval calibrated per series with the measured coverage" }
  - { v: "€0", e: "infrastructure: GitHub Actions, Hugging Face Hub, Render and GitHub Pages" }
enlaces:
  - { t: "Open the MarArg website (in Spanish)", url: "https://arielgiamportone.github.io/MarArg_Navigating_Data_public/" }
  - { t: "Repository", url: "https://github.com/arielgiamportone/MarArg_Navigating_Data_public" }
  - { t: "Zenodo (DOI)", url: "https://doi.org/10.5281/zenodo.25873703" }
  - { t: "Model registry (Hugging Face)", url: "https://huggingface.co/ArielGiamportone/mararg-forecast" }
  - { t: "API (docs)", url: "https://mararg-api-dogx.onrender.com/docs" }
diagramas:
  - { src: "circuito-en.svg", pie: "The whole loop: every month the data is downloaded, the models are retrained, a version is published to the registry, the API picks it up by itself and monitoring compares the forecast with what happened." }
galeria:
  - { src: "web-portada.png", pie: "Home: the three main fisheries with their season calendars. Photos from iNaturalist: Argentine hake, Diogo Luiz (CC BY); Argentine red shrimp, Gonzalo Bravo (CC BY-NC)." }
  - { src: "web-buques.png", pie: "Vessel catalogue: quota per species and holder (Disposición SSPyA 1/2026), gear, length and fishing hours." }
  - { src: "web-esfuerzo.png", pie: "Effort map: apparent fishing hours of the Argentine fleet in the EEZ, with Global Fishing Watch data. Coastline and boundaries from Natural Earth, without labels." }
  - { src: "web-milla201.png", pie: "«Milla 201»: apparent fishing by every flag on the high seas next to the EEZ, by year, flag and month. It is lawful activity under international law, not infringements." }
  - { src: "web-calamar.png", pie: "Illex squid season: 2026 cumulative landings against 2025, the 2014-2025 average and the 1997 record, and squid-jigger hours inside and outside the EEZ." }
  - { src: "web-cuotas.png", pie: "Quota and activity: each vessel's 2026 hubbsi hake quota against its fishing hours, with the warning that it does not measure compliance." }
  - { src: "web-estimacion.png", pie: "Satellite nowcast (shrimp): declared landings against the estimate from AIS fishing hours, with its 80 % interval and the mean error of each method since 2022." }
  - { src: "web-exportaciones.png", pie: "Exports according to INDEC: 12-month FOB value by species and by destination country." }
  - { src: "web-resumen.png", pie: "Monthly summary, built automatically with each update: each item links to its section. The arrows show the direction of the change, not whether it is good or bad." }
  - { src: "web-puerto.png", pie: "Port profile: the fleets landing in Mar del Plata, year by year since 2014, with a fixed colour per fleet." }
  - { src: "web-pronostico.png", pie: "Forecast: the series with its 80 % interval and each model's error against the seasonal naive forecast, served by the API." }
  - { src: "registro-modelos.png", pie: "The model registry on Hugging Face, with its card, metrics and versions." }
  - { src: "api-docs.png", pie: "The API on Render: health, series, forecast, model card and shared catalogue." }
---

## The problem

Argentina's marine fisheries land more than 800,000 tonnes a year, but the data is scattered: Ministry of Agriculture files on datos.gob.ar, tables that the Undersecretariat of Fisheries publishes and revises month by month, regulations with each vessel's quota, and the fleet's satellite signal. Knowing how much is landed in each port, of which species and by which fleet, and how much of that can be anticipated, first requires rebuilding a consistent series.

## Where it comes from

In 2024 MarArg was a master's project with already-cleaned 2010-2019 data and regression, random forest and neural network models evaluated with a random split. Their R² ranged from -0.18 to 0.02: they did not predict. Version 2.0 (12/2026) rebuilds it from scratch with one rule: measure the error properly and publish it even when the model loses.

## What I did

- **Data reproducible from the source**: download of the MAGyP files (1989-1999 and the 2010-2013 total) and of the Undersecretariat's six cross-tabulated tables (2014 onwards), each checked against its "Total" row, with port, fleet and species names unified and every file's provenance and hash recorded.
- **Cross-checking sources**: comparing the two sources, I found that the official 2010-2019 MAGyP file has correct yearly totals but tonnages by species, port and fleet shuffled across rows (45,000 t of shrimp in 2017 against 243,000 t). The breakdown now comes from the Undersecretariat, and the correction is documented. Gaps, such as 2000-2009, are shown, not filled.
- **Vessel catalogue and fishing effort**: the 2026 individual quotas per vessel and holder, read from Disposición SSPyA 1/2026 and checked against each annex's totals, matched by name and MMSI with Global Fishing Watch AIS activity (151 of 161 vessels with quota identified), and a map of fishing hours in 0.1° cells.
- **«Milla 201»**: fishing by every flag on the high seas next to the EEZ, from Global Fishing Watch AIS data: 666,736 hours by 579 vessels from 16 flags in 2025, 59 % Chinese. It is *apparent* and lawful activity on shared stocks such as Illex squid, not an infringement.
- **Illex squid season**: cumulative landings against other years and squid-jigger effort inside the EEZ and on the high seas, with a map and forecast. The forecast interval is wide at the peak, because the strength of each season varies a lot from year to year.
- **Quota and activity**: each vessel's and holder's hake quota against its satellite-measured fishing hours; in 2026, 12.5 % of the quota was held by vessels with no recorded fishing that year. It describes, it does not measure compliance: hours are not catches, quota is transferable and a vessel without fishing may be laid up or under repair. Along the way I fixed two wrecked vessels that the official annex listed as quota holders.
- **Satellite nowcast**: monthly squid and shrimp landings estimated from satellite-measured fishing hours and checked month by month against official figures (59 months, 2022-2026); it cuts the error by 43–57 % versus repeating last year. It is a cross-check, not a catch prediction or a detector of under-reporting. For hake it does not beat the time-series model, so it is not published: the rule is reapplied every month.
- **Exports**: from landings to markets, with value, price per kilo and destinations by species from INDEC data (USD 2.2 billion in 12 months, FOB value; half of it shrimp). 10.6 % of the value has no country because of statistical confidentiality, and the weight is that of the exported product, not of the landings.
- **Monthly summary**, generated automatically with each update: what changed, in short sentences linked to the detail; also by RSS.
- **Hake, shrimp and squid season pages**: each fishery with its cumulative landings, stocks or fleets, effort, forecast and exports. For hake, landings from the stock south of 41°S are compared with the sum of individual quotas as a reference, not a limit: the total allowable catch includes reserves that are not individual quota.
- **Visual redesign**: openly licensed species photos with credits (iNaturalist), season calendars, illustrative vessel silhouettes to the scale of their length, grouped navigation and global search; accessibility audit of 20 pages with no axe-core violations.
- **Profiles by port, species and fleet**: share, change, seasonality and dependence on a single species (HHI).
- **Forecasts evaluated without looking ahead**: ETS and SARIMA against the seasonal naive forecast, with a rolling origin (36 origins × 12 months) and MASE. Each series publishes the winner, and if "the same month last year" wins, that is what gets published. The 80 % interval is calibrated with the measured coverage.
- **An MLOps loop on free services**: monthly retraining in GitHub Actions, a versioned model registry on the Hugging Face Hub, a FastAPI API in Docker on Render that picks up each new version by itself, and monitoring that stores every issued forecast and compares it with actuals.
- **Its own website** on GitHub Pages, with no servers that fall asleep: profiles with their own link, species and fleet comparison, a CSV download for every chart, light and dark mode, and mobile use.
- **A shared catalogue** of species (with their FAO Alpha-3 code), ports and fleets, shared with CFP Audit Intelligence and Trawl Design Lab.

## How it is built

Python with pandas and statsmodels, a `mararg` package with tests and continuous integration, FastAPI in Docker, and a static website with ECharts and Leaflet regenerated every month. The Streamlit app of version 2.0 was replaced by the website. Library versions are pinned with `uv.lock`: the API refuses to load a model trained with different ones. Code under the MIT licence; the data keeps the licence and attribution of its sources: the Ministry of Agriculture (datos.gob.ar), the Undersecretariat of Fisheries and Aquaculture, Disposición SSPyA 1/2026, Global Fishing Watch and INDEC (foreign trade in goods).

## Part of something bigger

MarArg is one of the three pieces of the **fisheries data portal**, a proposal I am preparing for Fisheries Engineering at the UTN, together with [CFP Audit Intelligence](/en/projects/cfp-audit-intelligence/) and [Trawl Design Lab](/en/projects/trawlkit/). Each project publishes a manifest (`portal.yaml`) with its version, its stable interfaces and the codes it shares with the others.

## How to cite

Giamportone, A. L. (2027). *MarArg: plataforma de datos de la pesca marítima argentina, 1989-2026* (v2.3.0) [Software]. Zenodo. https://doi.org/10.5281/zenodo.25873703
