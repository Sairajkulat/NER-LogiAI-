# NER-LogiAI: AI/ML Module

Road-risk prediction for Assam, Arunachal Pradesh and Manipur (SIH 2026, Team ARKAVEDA).

## Setup
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt

## Structure
- notebooks/  exploration and model building (run in order 01, 02, ...)
- scripts/    data download and processing code
- api/        FastAPI model service
- models/     trained models (not committed)
- data/       raw and processed data (not committed, rebuilt by scripts)

## Data sources
OSM roads, SRTM elevation, Open-Meteo rainfall, NRSC landslide inventory.
