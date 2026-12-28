[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000644-blue)](https://doi.org/10.82901/nemar.nm000644)

# fNIRS Recording of Prefrontal Cortex during Turkish Relative Clause Processing

## Overview

BIDS-NIRS (`BIDS 1.10.0`, `DatasetType: raw`, SNIRF 1.1) conversion of `13` continuous-wave fNIRS recording(s) across `13` participant(s) (`1.5302` hours) from `10.6084/m9.figshare.21923175.v1` (Version `1`, `CC-BY-4.0`), accompanying `10.1111/ejn.15930`.

- **Cohort and recordings (`13` participant(s), `13` SNIRF recording(s), `1.5302` hours):** Converts all `13` participant continuous-wave prefrontal fNIRS recordings (`13` of `13` files in Figshare `10.6084/m9.figshare.21923175.v1`; Mutlu et al., 2023, Sections 2.1 and 3 report `14` healthy volunteers recruited and `1` excluded upstream due to a damaged fNIRS data file). Acquired on a `22`-channel NIRx NIRSport system at `7.8125 Hz (7.81 Hz)` across `8` sources and `7` detectors (`22` source-detector pairs measured at `760.0` nm and `850.0` nm = `44` `NIRSCWAMPLITUDE` channels per SNIRF file, `units: n/a`). The BIDS task entity `task-unknown` (preserved for S3 annex path stability) corresponds to the `24`-trial Turkish subject- and object-relative-clause (`12` SRC + `12` ORC) sentence comprehension task. SNIRF `MeasurementDate` tags are coarsened to `January 1` of the recording year (`YYYY-01-01`). Includes a 4-file regular-Git `derivatives/neuralreport/` quality-control summary. NeuralReport QC (`derivatives/neuralreport/`): `qc_passed=True` (`13/13` SNIRF recordings loaded).
- **Omitted upstream files:** The upstream `.rar` container archive, behavioural/analysis scripts, and internal `sourcedata/` crosswalk tables are omitted from this BIDS repository and remain available at `https://doi.org/10.6084/m9.figshare.21923175.v1`.

## Upstream data citation and published study

- **Upstream dataset (`SourceDatasets`):** Mutlu, Murat Can; Canbeyli, Reşit; Saybaşılı, Hale (2023). "fNIRS Recording of Prefrontal Cortex during Turkish Relative Clause Processing". Figshare, Version 1, https://doi.org/10.6084/m9.figshare.21923175.v1 (`CC-BY-4.0`).
- **Published study (`ReferencesAndLinks`):** Mutlu, M. C., Canbeyli, R., & Saybaşılı, H. (2023). *Functional near-infrared spectroscopy shows that object relative clauses are more demanding than subject relative clauses in Turkish*. *European Journal of Neuroscience*, 57(6), 982–994, https://doi.org/10.1111/ejn.15930.

## Licence and ethics status

- **Licence recorded for this deposit:** `CC-BY-4.0` (matching the upstream release `10.6084/m9.figshare.21923175.v1` Version `1` and covering the converted BIDS-NIRS files and `derivatives/neuralreport/`; see `LICENSE`).
- **Ethics approvals recorded in `dataset_description.json`:** `"The Human Research Ethical Committee of Bogaziçi University approved the study."` (see `10.1111/ejn.15930`).

## Directory layout
- `dataset_description.json`, `README.md`, `CHANGES`, `LICENSE`, `participants.tsv`, `participants.json`: BIDS root metadata and official CC-BY-4.0 license text.
- `sub-*/nirs/`: 13 subject directories (`sub-01` through `sub-14`, excluding `sub-06` whose upstream file was damaged) containing 13 continuous-wave SNIRF recordings (`*_task-unknown_nirs.snirf`, 44 channels at 7.8125 Hz (7.81 Hz)) with per-file `*_nirs.json`, `*_channels.tsv`, `*_events.tsv`, `*_optodes.tsv`, and `*_coordsystem.json`.
- `code/`: BIDS-NIRS conversion and QC scripts.
- `derivatives/neuralreport/`: 4-file automated signal-quality report (`report.html`, `summary.json`, `dataset_description.json`, `README.md`).
