# Strava to FOSS (notebooks)

[![AGPL License](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](https://opensource.org/licenses/AGPL-3.0)
[![Python Version](https://img.shields.io/badge/python-3.14%2B-blue)](https://python.org)
[![Code Style: Black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

A short and snappy collection of Jupyter Notebooks to turn Strava activity data in geo-spatial data you can interrogate, and blend it with OpenStreetMap data for recommendations and plotting.

![Project Screenshot](docs/screen1.png) <!-- Optional -->

## ✨ Features

- **Strava Export**: OAuth flow and API export /activities
- **GeoPandas**: Converting Strava activity data to geo-spatial data that can be interrogated
- **osmx**: OpenStreetMap integration for blending other data with the Strava data
- **Plotting**: Leaflet mapping and other plotting features, seen above and deployed on the repo
- **Deployment**: Deployment of the maps to Github Pages

## Roadmap

![Strava Screenshot](docs/screen2.png) <!-- Optional -->

Replicating this Strava screen:
- Elevation / Distance Map
- KM / Pace / Elev
- Distance, Elevation, Grade, Pace view 
- Avg strides
- Stopping / Walking view
- Forecasting for the route eg. based on last 10 runs expect performance increase / decrease

## Background 

This repo was originally created in 2025 and since then I have move on from Strava data. Strava in June 2026 decided to auth-gate their API due to scrappers [TechCrunch article, 2026. Strava declares war on scrapers - https://techcrunch.com/2026/06/01/strava-declares-war-on-scrapers-ahead-of-ipo/](https://techcrunch.com/2026/06/01/strava-declares-war-on-scrapers-ahead-of-ipo/).

I didn't wait for that change to release because I already didn't agree with Strava's changing terms that allowed for building AI models on the activity data [press.strava post, 2024, Updates to Strava API agreement - https://press.strava.com/articles/updates-to-stravas-api-agreement](https://press.strava.com/articles/updates-to-stravas-api-agreement).

In 2026 this repo is better structured and will move away from explaining how to get Strava data directly via API, and instead focus on processing exported data.

The repo will gradually add support for [OpenTracks, FOSS activity tracking - https://fxedel.gitlab.io/fdroid-website/en/packages/de.dennisguse.opentracks/](https://fxedel.gitlab.io/fdroid-website/en/packages/de.dennisguse.opentracks/) activity processing. 

The goal continues to be self-hosting and self-interogation of sport activity data. Own your data!

Older Jupyter notebooks have moved to archive. New format uses `uv` for environment management vs `miniconda`

## 📦 Installation

### Prerequisites
- Python 3.14+
- uv

### ⚙️ Configuration

> NB. Assuming you cloned the repo already, right?

Sync uv package with repo `pyproject.toml`

```
uv sync
```

### Data

Download your relevant region from [GeoFrabrik, OpenStreetMap Data extracts - https://download.geofabrik.de/](https://download.geofabrik.de/)
- Create the folder `./cached_geofiles`
- Place the files in `./cached_geofiles`

e.g UK/Lancashire

The Overpass API can be slow to respond. In general, it's sensible to protect the Overpass API from too many requests.

## 🚀 Usage

Create an IPython kernel to allow the local packages to be usable via kernel in Jupyter

Kernel will be available in both Jupyter IDE and VSCodium

```
uv run ipython kernel install --user --env VIRTUAL_ENV $(pwd)/.venv --name=strava-data-analysis
```

Start Jupyter Notebooks

```
uv run --with jupyter jupyter lab
```

Open `strava_data.ipynb` first and work through step until you downloaded `activities.geojson`

---

Before running a notebook select the correct kernel `strava-data-analysis`

Follow notebook instructions, from: `./generate_graphml.ipynb`

## 📚 Documentation

More docs within the notebooks.

Key sections:
- [Load OpenStreetMap extracts and save to .graphml](./generate_graphml.ipynb)
- [Load .graphml to visualize the network ](./load_graphml.ipynb)

...


## 🤝 Contributing

Contributions not accepted at this point.

## 🔍 Testing

Not implemented

## 🙏 Acknowledgements

Docs from:
- [GeoPandas](https://geopandas.org/en/stable/docs.html)
- [osmnx](https://osmnx.readthedocs.io/en/stable/index.html)
- [Pyrosm](https://pyrosm.readthedocs.io/en/latest/reference.html#pyrosm.pyrosm.OSM)
- [Leeds University posts](https://udsleeds.github.io/openinfra/articles/osm-python.html)

## Author

Alan Ionita @2026, @2025

## 📜 License
This project is licensed under the GNU Affero General Public License v3.0 - see the LICENSE file for details.

AGPL requires that:
- All modifications must be disclosed
- Network services using this code must release their source
- Derivative works must use same license
