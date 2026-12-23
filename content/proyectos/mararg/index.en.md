---
title: "MarArg · Argentine marine fisheries landings"
proyecto: mararg_navigating_data
translationKey: "proyecto-mararg"
url: "/en/projects/mararg/"
description: "Reproducible official landings data 2010-2026, profiles by port, species and fleet, and 12-month forecasts with their measured error, served by an MLOps loop built on free services."
subtitulo: "How much is landed, where and of which species, and how much of it can be anticipated? A 2024 project whose models did not predict, rebuilt with official data, measured error and an end-to-end MLOps loop."
indicadores:
  - { v: "2010-2026", e: "official monthly landings, rebuilt from the source" }
  - { v: "42", e: "tables from the Undersecretariat of Fisheries read and checked against their total" }
  - { v: "26", e: "series with a published model: total, ports, species and fleets" }
  - { v: "17 of 26", e: "series where the model beats the seasonal naive forecast" }
  - { v: "80 %", e: "interval calibrated per series with the measured coverage" }
  - { v: "€0", e: "infrastructure: GitHub Actions, Hugging Face Hub, Render and Streamlit" }
enlaces:
  - { t: "Open the app in a new tab", url: "https://mararg.streamlit.app" }
  - { t: "Repository", url: "https://github.com/arielgiamportone/MarArg_Navigating_Data_public" }
  - { t: "Model registry (Hugging Face)", url: "https://huggingface.co/ArielGiamportone/mararg-forecast" }
  - { t: "API (docs)", url: "https://mararg-api-dogx.onrender.com/docs" }
diagramas:
  - { src: "circuito-en.svg", pie: "The whole loop: every month the data is downloaded, the models are retrained, a version is published to the registry, the API picks it up by itself and monitoring compares the forecast with what happened." }
galeria:
  - { src: "app-panorama.png", pie: "Overview: the last 12 months against the previous year, and the monthly series since 2010." }
  - { src: "app-puerto.png", pie: "Port profile: national share, seasonality and yearly trend." }
  - { src: "app-pronostico.png", pie: "Forecast: each model's error against the seasonal naive forecast and the interval's real coverage, served by the API." }
  - { src: "registro-modelos.png", pie: "The model registry on Hugging Face, with its card, metrics and versions." }
  - { src: "api-docs.png", pie: "The API on Render: health, series, forecast, model card and shared catalogue." }
---

## The problem

Argentina's marine fisheries land more than 800,000 tonnes a year, but the data is scattered: up to 2019 in Ministry of Agriculture files on datos.gob.ar, and since 2020 in tables that the Undersecretariat of Fisheries publishes and revises month by month. Knowing how much is landed in each port, of which species and by which fleet, and how much of that can be anticipated, first requires rebuilding a consistent series.

## Where it comes from

In 2024 MarArg was a master's project with already-cleaned 2010-2019 data and regression, random forest and neural network models evaluated with a random split. Their R² ranged from -0.18 to 0.02: they did not predict. Version 2.0 (12/2026) rebuilds it from scratch with one rule: measure the error properly and publish it even when the model loses.

## What I did

- **Data reproducible from the source**: download of the MAGyP files (2010-2019) and of the Undersecretariat's six cross-tabulated tables (2020 onwards), each checked against its "Total" row, with port, fleet and species names unified and every file's provenance and hash recorded.
- **Honest about the gaps**: November and December 2019 are incomplete at the source and are estimated with a stated method; the two sources classify fleets differently, so fleets are modelled from 2020 only.
- **Profiles by port, species and fleet**: share, change, seasonality and dependence on a single species (HHI).
- **Forecasts evaluated without looking ahead**: ETS and SARIMA against the seasonal naive forecast, with a rolling origin (36 origins × 12 months) and MASE. Each series publishes the winner, and if "the same month last year" wins, that is what gets published. The 80 % interval is calibrated with the measured coverage.
- **An MLOps loop on free services**: monthly retraining in GitHub Actions, a versioned model registry on the Hugging Face Hub, a FastAPI API in Docker on Render that picks up each new version by itself, and monitoring that stores every issued forecast and compares it with actuals.
- **A shared catalogue** of species (with their FAO Alpha-3 code), ports and fleets, shared with CFP Audit Intelligence and Trawl Design Lab.

## How it is built

Python with pandas and statsmodels, a `mararg` package with tests and continuous integration, FastAPI in Docker, Streamlit and Plotly. Library versions are pinned with `uv.lock`: the API refuses to load a model trained with different ones. Code under the MIT licence; the data keeps the licence and attribution of its official sources.

## Part of something bigger

MarArg is one of the three pieces of the **fisheries data portal**, a proposal I am preparing for Fisheries Engineering at the UTN, together with [CFP Audit Intelligence](/en/projects/cfp-audit-intelligence/) and [Trawl Design Lab](/en/projects/trawlkit/). Each project publishes a manifest (`portal.yaml`) with its version, its stable interfaces and the codes it shares with the others.
