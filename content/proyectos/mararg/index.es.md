---
title: "MarArg · desembarques de la pesca marítima argentina"
proyecto: mararg_navigating_data
translationKey: "proyecto-mararg"
url: "/proyectos/mararg/"
description: "Datos oficiales de desembarques 2010-2026 reproducibles, ficha por puerto, especie y flota, y pronóstico a 12 meses con su error medido, servido por un circuito MLOps con servicios gratuitos."
subtitulo: "¿Cuánto se desembarca, dónde y de qué especie, y cuánto se puede anticipar? Un proyecto de 2024 cuyos modelos no predecían, rehecho con datos oficiales, error medido y un circuito MLOps de punta a punta."
indicadores:
  - { v: "2010-2026", e: "desembarques mensuales oficiales, reconstruidos desde la fuente" }
  - { v: "42", e: "tablas de la Subsecretaría de Pesca leídas y comprobadas contra su total" }
  - { v: "26", e: "series con modelo publicado: total, puertos, especies y flotas" }
  - { v: "17 de 26", e: "series en las que el modelo mejora al ingenuo estacional" }
  - { v: "80 %", e: "intervalo calibrado por serie con la cobertura medida" }
  - { v: "0 €", e: "de infraestructura: GitHub Actions, Hugging Face Hub, Render y Streamlit" }
enlaces:
  - { t: "Abrir la app en otra pestaña", url: "https://mararg.streamlit.app" }
  - { t: "Repositorio", url: "https://github.com/arielgiamportone/MarArg_Navigating_Data_public" }
  - { t: "Registro de modelos (Hugging Face)", url: "https://huggingface.co/ArielGiamportone/mararg-forecast" }
  - { t: "API (documentación)", url: "https://mararg-api-dogx.onrender.com/docs" }
diagramas:
  - { src: "circuito.svg", pie: "El circuito completo: cada mes se descargan los datos, se reentrena, se publica una versión en el registro, la API la toma sola y el monitoreo compara lo pronosticado con lo que pasó." }
galeria:
  - { src: "app-panorama.png", pie: "Panorama: los últimos 12 meses frente al año anterior y la serie mensual desde 2010." }
  - { src: "app-puerto.png", pie: "Ficha de puerto: participación nacional, estacionalidad y evolución anual." }
  - { src: "app-pronostico.png", pie: "Pronóstico: el error de cada modelo frente al ingenuo estacional y la cobertura real del intervalo, servido por la API." }
  - { src: "registro-modelos.png", pie: "El registro de modelos en Hugging Face, con su ficha, métricas y versiones." }
  - { src: "api-docs.png", pie: "La API en Render: salud, series, pronóstico, ficha del modelo y catálogo común." }
---

## El problema

La pesca marítima argentina desembarca más de 800.000 toneladas al año, pero los datos están repartidos: hasta 2019 en archivos del Ministerio de Agricultura en datos.gob.ar y desde 2020 en tablas que la Subsecretaría de Pesca publica y corrige mes a mes. Saber cuánto se desembarca en cada puerto, de qué especie y con qué flota, y cuánto de eso se puede anticipar, exige primero reconstruir una serie coherente.

## De dónde viene

En 2024 MarArg fue un proyecto de máster con datos 2010-2019 ya limpios y modelos de regresión, bosques aleatorios y redes neuronales evaluados con partición aleatoria. Su R² quedaba entre -0,18 y 0,02: no predecían. La versión 2.0 (12/2026) lo rehace desde cero con una regla: medir el error de verdad y publicarlo aunque el modelo pierda.

## Qué hice

- **Datos reproducibles desde la fuente**: descarga de los archivos del MAGyP (2010-2019) y de las seis tablas cruzadas de la Subsecretaría de Pesca (2020 en adelante), cada una comprobada contra su fila «Total», con nombres de puertos, flotas y especies unificados y la procedencia de cada archivo con su hash.
- **Honestidad con los huecos**: noviembre y diciembre de 2019 están incompletos en la fuente y se estiman con un método declarado; las flotas se clasifican distinto en las dos fuentes y se modelan solo desde 2020.
- **Ficha por puerto, especie y flota**: participación, variación, estacionalidad y dependencia de una sola especie (índice HHI).
- **Pronóstico evaluado sin mirar el futuro**: ETS y SARIMA frente al ingenuo estacional, con origen móvil (36 orígenes × 12 meses) y MASE. En cada serie se publica el que gana, y si gana «el mismo mes del año anterior», se publica ese. El intervalo del 80 % se calibra con la cobertura medida.
- **Circuito MLOps con servicios gratuitos**: reentreno mensual en GitHub Actions, registro de modelos versionado en Hugging Face Hub, API FastAPI en Docker en Render que toma sola cada versión nueva, y monitoreo que guarda cada pronóstico emitido y lo compara con lo observado.
- **Catálogo común** de especies (con su código Alfa-3 de la FAO), puertos y flotas, compartido con CFP Audit Intelligence y Trawl Design Lab.

## Cómo está hecho

Python con pandas y statsmodels, paquete `mararg` con pruebas e integración continua, FastAPI en Docker, Streamlit y Plotly. Versiones de librerías fijadas con `uv.lock`: la API se niega a cargar un modelo entrenado con otras. Código bajo licencia MIT; los datos conservan la licencia y la atribución de sus fuentes oficiales.

## Parte de algo más grande

MarArg es una de las tres piezas del **Portal de datos pesqueros**, una propuesta que estoy preparando para Ingeniería Pesquera de la UTN, junto con [CFP Audit Intelligence](/proyectos/cfp-audit-intelligence/) y [Trawl Design Lab](/proyectos/trawlkit/). Cada proyecto publica un manifiesto (`portal.yaml`) con su versión, sus interfaces estables y los códigos que comparte con los demás.
