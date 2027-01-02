---
title: "MarArg · desembarques de la pesca marítima argentina"
proyecto: mararg_navigating_data
translationKey: "proyecto-mararg"
url: "/proyectos/mararg/"
description: "Plataforma de datos de la pesca marítima argentina: desembarques oficiales desde 1989, catálogo de buques con cuotas y actividad satelital, mapa de esfuerzo pesquero y pronóstico a 12 meses con su error medido, sobre un circuito MLOps con servicios gratuitos."
subtitulo: "¿Cuánto se desembarca, dónde, de qué especie, con qué buques, y cuánto se puede anticipar? Un proyecto de 2024 cuyos modelos no predecían, rehecho como plataforma abierta con datos oficiales, error medido y un circuito MLOps de punta a punta."
indicadores:
  - { v: "1989-2026", e: "desembarques oficiales, reconstruidos desde la fuente (sin 2000-2009, que no se publican)" }
  - { v: "78", e: "tablas de la Subsecretaría de Pesca leídas y comprobadas contra su total" }
  - { v: "575", e: "buques en el catálogo: 161 con cuota CITC 2026, cruzados con su actividad AIS" }
  - { v: "579", e: "buques de 16 banderas pescando en la alta mar junto a la ZEE en 2025 (Milla 201)" }
  - { v: "12,5 %", e: "de la cuota de merluza hubbsi 2026 en buques sin pesca registrada en el año (no mide cumplimiento)" }
  - { v: "USD 2.219 M", e: "exportados en pescados y mariscos en 12 meses (dic 2025 – nov 2026), valor FOB según el INDEC" }
  - { v: "22 de 26", e: "series en las que el modelo mejora al ingenuo estacional" }
  - { v: "80 %", e: "intervalo calibrado por serie con la cobertura medida" }
  - { v: "0 €", e: "de infraestructura: GitHub Actions, Hugging Face Hub, Render y GitHub Pages" }
enlaces:
  - { t: "Abrir la web de MarArg", url: "https://arielgiamportone.github.io/MarArg_Navigating_Data_public/" }
  - { t: "Repositorio", url: "https://github.com/arielgiamportone/MarArg_Navigating_Data_public" }
  - { t: "Zenodo (DOI)", url: "https://doi.org/10.5281/zenodo.25873703" }
  - { t: "Registro de modelos (Hugging Face)", url: "https://huggingface.co/ArielGiamportone/mararg-forecast" }
  - { t: "API (documentación)", url: "https://mararg-api-dogx.onrender.com/docs" }
diagramas:
  - { src: "circuito.svg", pie: "El circuito completo: cada mes se descargan los datos, se reentrena, se publica una versión en el registro, la API la toma sola y el monitoreo compara lo pronosticado con lo que pasó." }
galeria:
  - { src: "web-portada.png", pie: "Portada: las tres grandes pesquerías con su calendario de temporada. Fotos de iNaturalist: merluza hubbsi, Diogo Luiz (CC BY); langostino, Gonzalo Bravo (CC BY-NC)." }
  - { src: "web-buques.png", pie: "Catálogo de buques: cuota por especie y titular (Disposición SSPyA 1/2026), arte, eslora y horas de pesca." }
  - { src: "web-esfuerzo.png", pie: "Mapa de esfuerzo: horas de pesca aparente de la flota argentina en la ZEE, con datos de Global Fishing Watch. Costa y límites de Natural Earth, sin rótulos." }
  - { src: "web-milla201.png", pie: "Milla 201: pesca aparente de todas las banderas en la alta mar junto a la ZEE, por año, bandera y mes. Es actividad legal según el derecho internacional, no infracciones." }
  - { src: "web-calamar.png", pie: "Temporada de calamar Illex: desembarque acumulado de 2026 frente a 2025, el promedio 2014-2025 y el récord de 1997, y horas de los poteros dentro y fuera de la ZEE." }
  - { src: "web-cuotas.png", pie: "Cuota y actividad: la cuota de merluza hubbsi 2026 de cada buque frente a sus horas de pesca, con la advertencia de que no mide cumplimiento." }
  - { src: "web-estimacion.png", pie: "Estimación satelital del mes (langostino): lo declarado frente a lo estimado con las horas de pesca AIS, con su intervalo del 80 % y el error medio de cada método desde 2022." }
  - { src: "web-exportaciones.png", pie: "Exportaciones según el INDEC: valor FOB de 12 meses por especie y por país de destino." }
  - { src: "web-resumen.png", pie: "Resumen del mes, armado solo con cada actualización: cada punto enlaza a su sección. Los signos indican el sentido del cambio, no si es bueno o malo." }
  - { src: "web-puerto.png", pie: "Ficha de puerto: las flotas que descargan en Mar del Plata, año por año desde 2014, con un color fijo por flota." }
  - { src: "web-pronostico.png", pie: "Pronóstico: la serie con su intervalo del 80 % y el error de cada modelo frente al ingenuo estacional, servido por la API." }
  - { src: "registro-modelos.png", pie: "El registro de modelos en Hugging Face, con su ficha, métricas y versiones." }
  - { src: "api-docs.png", pie: "La API en Render: salud, series, pronóstico, ficha del modelo y catálogo común." }
---

## El problema

La pesca marítima argentina desembarca más de 800.000 toneladas al año, pero los datos están repartidos: archivos del Ministerio de Agricultura en datos.gob.ar, tablas que la Subsecretaría de Pesca publica y corrige mes a mes, normas con las cuotas de cada buque y la señal satelital de la flota. Saber cuánto se desembarca en cada puerto, de qué especie y con qué flota, y cuánto de eso se puede anticipar, exige primero reconstruir una serie coherente.

## De dónde viene

En 2024 MarArg fue un proyecto de máster con datos 2010-2019 ya limpios y modelos de regresión, bosques aleatorios y redes neuronales evaluados con partición aleatoria. Su R² quedaba entre -0,18 y 0,02: no predecían. La versión 2.0 (12/2026) lo rehace desde cero con una regla: medir el error de verdad y publicarlo aunque el modelo pierda.

## Qué hice

- **Datos reproducibles desde la fuente**: descarga de los archivos del MAGyP (1989-1999 y el total 2010-2013) y de las seis tablas cruzadas de la Subsecretaría de Pesca (2014 en adelante), cada una comprobada contra su fila «Total», con nombres de puertos, flotas y especies unificados y la procedencia de cada archivo con su hash.
- **Control cruzado entre fuentes**: al comparar las dos fuentes detecté que el archivo oficial 2010-2019 del MAGyP trae bien los totales anuales, pero las toneladas por especie, puerto y flota cruzadas entre filas (45.000 t de langostino en 2017 frente a 243.000 t). El desglose sale ahora de la Subsecretaría, y la corrección está documentada. Los huecos, como 2000-2009, se muestran, no se rellenan.
- **Catálogo de buques y esfuerzo pesquero**: las cuotas individuales de 2026 por buque y titular, leídas de la Disposición SSPyA 1/2026 y controladas contra los totales de cada anexo, cruzadas por nombre y MMSI con la actividad AIS de Global Fishing Watch (151 de 161 buques con cuota identificados), y un mapa de horas de pesca en celdas de 0,1°.
- **Milla 201**: la pesca de todas las banderas en la alta mar junto a la ZEE, con datos satelitales (AIS) de Global Fishing Watch: en 2025, 666.736 horas de 579 buques de 16 banderas, el 59 % chinas. Es actividad *aparente* y legal sobre recursos compartidos como el calamar Illex, no una infracción.
- **Temporada de calamar Illex**: el desembarque acumulado frente a otros años y el esfuerzo de los poteros dentro de la ZEE y en la alta mar, con su mapa y pronóstico. El intervalo del pronóstico es ancho en el pico: la intensidad de cada temporada varía mucho de un año a otro.
- **Cuota y actividad**: la cuota de merluza de cada buque y titular frente a sus horas de pesca medidas por satélite; en 2026, el 12,5 % de la cuota estaba asignada a buques sin pesca registrada en el año. Describe, no mide cumplimiento: las horas no son capturas, la cuota es transferible y un buque sin pesca puede estar amarrado o en reparación. De paso corregí dos buques siniestrados que el anexo oficial registraba como titulares.
- **Estimación satelital del mes**: el desembarque de calamar y langostino estimado con las horas de pesca medidas por satélite, evaluado mes a mes contra el dato oficial (59 meses, 2022-2026); reduce el error entre un 43 % y un 57 % frente a repetir el año anterior. Es un control cruzado, no una predicción ni una detección de subdeclaración. En merluza no mejora a la serie temporal y no se publica: la regla se vuelve a aplicar cada mes.
- **Exportaciones**: del desembarque al mercado, con el valor, el precio por kilo y los destinos de cada especie según el INDEC (USD 2.219 millones en 12 meses, valor FOB; la mitad, langostino). El 10,6 % del valor figura sin país por secreto estadístico, y el peso es el del producto exportado, no el desembarcado.
- **Resumen del mes** generado solo con cada actualización: lo que cambió, en frases cortas y con enlace al detalle; también por RSS.
- **Temporadas de merluza, langostino y calamar**: cada pesquería con su desembarque acumulado, stocks o flotas, esfuerzo, pronóstico y exportaciones. En merluza, el desembarque del stock Sur del 41° se compara con la suma de las cuotas individuales como referencia, no como límite: la captura máxima permisible incluye reservas que no son cuota individual.
- **Rediseño visual**: fotos de especies con licencia libre y su crédito (iNaturalist), calendario de temporada, siluetas ilustrativas de buques a escala de su eslora, menú por grupos y buscador global; auditoría de accesibilidad en 20 páginas sin violaciones de axe-core.
- **Ficha por puerto, especie y flota**: participación, variación, estacionalidad y dependencia de una sola especie (índice HHI).
- **Pronóstico evaluado sin mirar el futuro**: ETS y SARIMA frente al ingenuo estacional, con origen móvil (36 orígenes × 12 meses) y MASE. En cada serie se publica el que gana, y si gana «el mismo mes del año anterior», se publica ese. El intervalo del 80 % se calibra con la cobertura medida.
- **Circuito MLOps con servicios gratuitos**: reentreno mensual en GitHub Actions, registro de modelos versionado en Hugging Face Hub, API FastAPI en Docker en Render que toma sola cada versión nueva, y monitoreo que guarda cada pronóstico emitido y lo compara con lo observado.
- **Web propia** en GitHub Pages, sin servidores que se duerman: fichas con enlace propio, comparación de especies y flotas, descarga en CSV de cada gráfico, modo claro y oscuro, y uso en el celular.
- **Catálogo común** de especies (con su código Alfa-3 de la FAO), puertos y flotas, compartido con CFP Audit Intelligence y Trawl Design Lab.

## Cómo está hecho

Python con pandas y statsmodels, paquete `mararg` con pruebas e integración continua, FastAPI en Docker, y una web estática con ECharts y Leaflet que se regenera cada mes. La app de Streamlit de la versión 2.0 quedó reemplazada por la web. Versiones de librerías fijadas con `uv.lock`: la API se niega a cargar un modelo entrenado con otras. Código bajo licencia MIT; los datos conservan la licencia y la atribución de sus fuentes: Ministerio de Agricultura (datos.gob.ar), Subsecretaría de Pesca y Acuicultura, Disposición SSPyA 1/2026, Global Fishing Watch e INDEC (comercio exterior de bienes).

## Parte de algo más grande

MarArg es una de las tres piezas del **Portal de datos pesqueros**, una propuesta que estoy preparando para Ingeniería Pesquera de la UTN, junto con [CFP Audit Intelligence](/proyectos/cfp-audit-intelligence/) y [Trawl Design Lab](/proyectos/trawlkit/). Cada proyecto publica un manifiesto (`portal.yaml`) con su versión, sus interfaces estables y los códigos que comparte con los demás.

## Cómo citar

Giamportone, A. L. (2027). *MarArg: plataforma de datos de la pesca marítima argentina, 1989-2026* (v2.3.0) [Software]. Zenodo. https://doi.org/10.5281/zenodo.25873703
