<p align="center">
  <img src="docs/banner.jpg" alt="StormEngine — short-range weather forecasting over the Adriatic Sea" width="100%">
  <br><sub>Imagery: Esri World Imagery</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-model-EE4C2C?logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/Flask-demo-000000?logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/Data-ERA5%20%C2%B7%20HadISD%20%C2%B7%20regional%20networks-0b1f3a" alt="Data">
  <img src="https://img.shields.io/badge/Region-Upper%20Adriatic-257de0" alt="Region: Upper Adriatic">
  <img src="https://img.shields.io/badge/Status-In%20progress-f2a600" alt="Status: in progress">
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#pipeline">Pipeline</a> ·
  <a href="#observation-network">Observation network</a> ·
  <a href="#model">Model</a> ·
  <a href="#live-demo">Live demo</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#repository-layout">Repository layout</a> ·
  <a href="#data-sources">Data sources</a>
</p>

---

<a id="overview"></a>

## Overview

**StormEngine** is a research pipeline for **short-range, high-resolution weather forecasting over the Adriatic Sea**, starting from the northern Adriatic coast: Veneto, Friuli Venezia Giulia, Emilia-Romagna and Marche.

It collects real-time observations from regional weather networks, aggregates and quality-controls them against ERA5 reanalysis and HadISD station data, and trains a deep-learning model that turns sparse ground observations into dense, high-resolution forecast maps.

| Variable | ERA5 field | Role in the model |
|---|---|---|
| Temperature at 2 m | `t2m` (ERA5-Land) | forecast target |
| Precipitation | `tp` (ERA5-Land) | forecast target |
| Mean sea-level pressure | `msl` | station input |
| Wind at 10 m and gusts | `u10`, `v10`, `i10fg` | station input |

> [!NOTE]
> **Goal.** Reanalysis grids such as ERA5 (0.25°, about 25 km) are too coarse for local coastal weather. StormEngine uses the few hundred stations along the coast to produce forecast maps at 1 km resolution for the next hours.

---

<a id="pipeline"></a>

## Pipeline

<p align="center">
  <img src="docs/pipeline.png" alt="StormEngine pipeline: observation sources, aggregation and quality control, SetConv encoder, processor, U-Net decoder, live demo" width="100%">
</p>

| Step | What happens | Folder |
|---|---|---|
| **Collect** | Scrapers and downloaders pull raw observations and reanalysis from public sources and normalise them into one CSV schema (`station_id, sensor_code, dt, value, lat, lon, ...`). | collectors, `era5_data.py` |
| **Aggregate and check** | Sources are merged, co-located with the nearest ERA5 grid points and quality-controlled, producing the datasets used for training. | `DataAggregation/` |
| **Forecast** | A three-stage model turns irregular point observations into a gridded, high-resolution forecast. | `modelML/` |
| **Show** | A Flask web app displays short-range forecasts on an interactive map of the upper Adriatic. | `demo/` |

---

<a id="observation-network"></a>

## Observation network

<p align="center">
  <img src="docs/station_network.png" alt="Map of the 752 regional stations by network and the 151 HadISD stations over the Adriatic, with the ERA5 domain" width="80%">
</p>

| Network | Stations | Coverage | Access |
|---|--:|---|---|
| Protezione Civile FVG | 249 | Friuli Venezia Giulia | real-time scraper |
| ARPAV | 223 | Veneto | real-time, public JSON APIs |
| ARPAE | 158 | Emilia-Romagna, coastal area | real-time scraper |
| MeteoHub (ItaliaMeteo / Cineca) | 122 | Marche coast | real-time, credentials required |
| HadISD (Met Office) | 151 | whole Adriatic basin | station archive, 2024 |
| ERA5 / ERA5-Land | 0.25° grid | 39–46.5° N, 12–20° E | reanalysis, Copernicus CDS |

The 752 regional stations are merged into a single, flagged dataset. HadISD stations are co-located with the ERA5 grid to measure the reanalysis bias station by station before training.

---

<a id="model"></a>

## Model

The forecasting model follows an **encoder → processor → decoder** design.

| Stage | Architecture | What it does | Status |
|---|---|---|---|
| **1 · Encoder** | SetConv: point-wise MLP, Gaussian pooling, convolutional grid decoder | Converts sparse, irregular station observations into a gridded representation. Pre-trained on ERA5: pressure and wind sampled at 20 fixed station locations are used to reconstruct the ERA5-Land temperature and precipitation fields. | pre-trained on ERA5; fine-tuning on DPC FVG stations next |
| **2 · Processor** | spatio-temporal model on the coarse grid | Steps the gridded state forward in time, up to 48 hourly frames. | in progress |
| **3 · Decoder** | U-Net with skip connections | Upsamples each coarse frame into a 1 km forecast map, one time step at a time. | implemented |

For deployment, the trained model is designed to be exported to ONNX and served by a Rust inference backend that writes the forecasts as GeoTIFF files.

---

<a id="live-demo"></a>

## Live demo

<p align="center">
  <img src="docs/demo_map.png" alt="StormEngine web demo: interactive map of the upper Adriatic with stations, hourly forecast points and event layers" width="100%">
</p>

The demo is a Flask application (`demo/app.py`) that serves an interactive map of the upper Adriatic:

- an hourly forecast slider, with the forecast points drawn over OSM, satellite or Bing basemaps;
- thunderstorm and extreme-event layers;
- live AIS ship tracking (`demo/ais_worker.py`), with a field to follow a ship by MMSI.

The forecast overlay currently comes from a cached Open-Meteo forecast. It will be replaced by StormEngine's own forecast once the model is complete.

---

<a id="quick-start"></a>

## Quick start

```bash
# 1. install the packages for the part of the pipeline you need
pip install pandas numpy xarray requests cdsapi folium torch flask websockets

# 2. run a collector on its own, e.g. ARPAV Veneto
python ARPAV_veneto/ARPAV-veneto.py

# 3. start the live demo
cd demo
python app.py
```

> [!IMPORTANT]
> `era5_data.py` needs valid Copernicus CDS credentials. `ARPAM_marche/meteohub.py` needs MeteoHub credentials set as environment variables (`MH_USERNAME`, `MH_PASSWORD`); see the script header for details.

---

<a id="repository-layout"></a>

## Repository layout

```
ARPAE_emilia/            # ARPAE (Emilia-Romagna) real-time scraper → ARPAE_coastal_latest.csv
ARPAM_marche/            # MeteoHub (Marche) real-time scraper → ARPAM_coastal_latest.csv
ARPAV_veneto/            # ARPAV (Veneto) real-time scraper → ARPAV_latest.csv
DataAggregation/         # merge, co-locate and quality-control all sources
  Colocation/            # ERA5 × DPC station co-location (bilinear interpolation)
  DPC/                   # regional networks merged into one flagged dataset, QC plots
  ERA5/                  # ERA5 grid data-quality checks
  HadISD/                # HadISD × ERA5 co-location, bias and quality analysis
  Seasonality_ERA5/      # seasonal analysis of ERA5 variables
demo/                    # live demo: Flask server, AIS listener, map front-end
docs/                    # README images
DPC_friuli/              # Protezione Civile FVG real-time scraper → DPC_latest.csv
HadISD_Adriatic/         # HadISD (Met Office) station archive downloader
MeteoHub_Adriatic/       # MeteoHub bulk station data and aggregation notebook
modelML/                 # forecasting model
  01_encoder_setconv.ipynb   # Stage 1: SetConv encoder (sparse → grid)
  Processor.ipynb            # Stage 2: spatio-temporal processor
  Decoder.ipynb              # Stage 3: U-Net decoder (1 km forecast)
era5_data.py             # downloads ERA5 / ERA5-Land reanalysis (Copernicus CDS)
README.md
stations_map.ipynb       # plots all collected stations on one map
```

---

<a id="data-sources"></a>

## Data sources

| Source | Provider | Used for |
|---|---|---|
| [ARPAE Emilia-Romagna](https://dati-simc.arpae.it/) | ARPAE | real-time observations |
| [ARPAV Veneto](https://api.arpa.veneto.it/) | ARPAV | real-time observations |
| [Protezione Civile FVG](https://monitor.protezionecivile.fvg.it/) | Regione FVG | real-time observations |
| [MeteoHub](https://meteohub.agenziaitaliameteo.it/) | Agenzia ItaliaMeteo, Cineca | real-time station sensors |
| [HadISD](https://www.metoffice.gov.uk/hadobs/hadisd/) | Met Office | station archive and bias analysis |
| [ERA5 / ERA5-Land](https://cds.climate.copernicus.eu/) | Copernicus Climate Data Store | reanalysis, pre-training targets |
| [Open-Meteo](https://open-meteo.com/) | Open-Meteo | forecast overlay in the demo |

## Contact

**Davide Galluzzo** — [LinkedIn](https://www.linkedin.com/in/davide-galluzzo-91a0b5205/) · [GitHub](https://github.com/galluzzodavide)
