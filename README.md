# SkyBrightness — Methodology & Technical Note

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25683203.svg)](https://doi.org/10.5281/zenodo.25683203)

This repository hosts the public technical note and citation metadata for **SkyBrightness** ([skybrightness.eu](https://skybrightness.eu)), a computational platform that generates modeled zenith night-sky brightness estimates across Extended Europe at native 30-metre spatial resolution.

No proprietary calculation engine code is published here.

## Technical Note

- **File:** [`SkyBrightness_30m_Technical_Note_2027.pdf`](./SkyBrightness_30m_Technical_Note_2027.pdf)
- **DOI:** [https://doi.org/10.5281/zenodo.25683203](https://doi.org/10.5281/zenodo.25683203)
- **Zenodo record:** [https://zenodo.org/record/25683203](https://zenodo.org/record/25683203)
- **Version:** 1.0 (2026-12-27)
- **License:** CC BY 4.0

## Abstract

SkyBrightness couples NOAA/EOG VIIRS Day/Night Band (DNB) upward radiance observations (8,463,915 source pixels across the continental run) with the Copernicus GLO-30 Digital Elevation Model (DEM) to compute line-of-sight terrain shielding, 360-degree horizon obstruction profiles, sky view factor (SVF), and multiple atmospheric scattering across 953 macro-tiles of 100 x 100 km each in EPSG:3035 (covering approximately 6,746,058.5 km², excluding Russia).

Continental modeled summary statistics (cache 2026-12-23 UTC) yield a median zenith brightness of 21.63 mag/arcsec², a 99th percentile of 22.00 mag/arcsec², and 55.3% dark-sky area (Bortle class 3 or darker). Representative alpine case outputs are documented for Val di Rabbi (summer baseline 21.91 mag/arcsec², winter snow-albedo scenario S4 21.57 mag/arcsec², delta -0.34 mag/arcsec², 75% modeled terrain shielding, 69% SVF) and Monte Baldo (elevation 61–2,204 m, peak ridge shielding 85%).

## Links

- Platform: [https://skybrightness.eu](https://skybrightness.eu)
- Methodology page: [https://skybrightness.eu/methodology](https://skybrightness.eu/methodology)
- Citation metadata: [`CITATION.cff`](./CITATION.cff)

## Modeling Notice

All outputs produced by SkyBrightness are clear-sky, Moon-free **modeled estimates** and do not substitute calibrated on-site Sky Quality Meter (SQM) measurements, which remain required for empirical field verification and official dark-sky site certification.
