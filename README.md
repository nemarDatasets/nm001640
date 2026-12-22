[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001640-blue)](https://doi.org/10.82901/nemar.nm001640)

# Single-trial assessment of gamma-frequency brain oscillations targeted by transcranial alternating current stimulation (tACS) dataset

This raw human OPM-MEG BIDS conversion contains 76 recordings from the 19 participants distributed from the upstream study. The associated paper reports 21 enrolled adults, with three exclusions; the distributed participants are `sub-p01`, `sub-p02`, `sub-p03`, `sub-p04`, `sub-p05`, `sub-p06`, `sub-p07`, `sub-p08`, `sub-p09`, `sub-p10`, `sub-p11`, `sub-p12`, `sub-p13`, `sub-p14`, `sub-p16`, `sub-p17`, `sub-p18`, `sub-p20`, and `sub-p21`.

Source: immutable GIN dataset DOI [10.12751/g-node.d672r2](https://doi.gin.g-node.org/10.12751/g-node.d672r2/), published 2025-07-31 under CC BY 4.0. The BIDS `Name` and `Authors` reproduce that registry record.

## Labels and scope

- `ses-control` and `ses-exp` reproduce the upstream `control` and `exp` directory names.
- `task-auditorygamma` summarizes the documented auditory gamma-frequency stimulation task.
- `acq-nostim` and `acq-stim` reproduce the upstream `no_stim.xdf` and `stim.xdf` filenames.
- Sixteen OPM channels explicitly listed by the upstream README are retained as MEG, with the documented sound and tACS ADC channels retained as miscellaneous channels. The additional XDF channel `00:04:50` is omitted because the upstream README does not include it in the declared 16-channel OPM list and does not document its role.

There are 38 sessions in total (2 sessions per subject: `ses-control`, `ses-exp`), and 76 recordings total (4 recordings per subject: the `acq-nostim` and `acq-stim` recordings in each session). Each of the 76 recordings has exactly 16 MEG channels plus 2 miscellaneous channels, for 18 channels total, and every recording has a sampling rate of exactly 1000 Hz. These counts and rates are repeated in every recording sidecar (`*_meg.json`); no `*_channels.tsv` or `*_scans.tsv` files are present.

The XDF container, behavioral `.npy` files, repository metadata, and participant-response values are not distributed in this BIDS tree. Raw ExperimentMarkers codes are preserved in `events.tsv`; their meanings were not documented upstream and are not inferred. The source XDF acquisition datetimes and hostnames are not carried into the FIF files.

The upstream GIN record does not state an ethics approval. The associated Jonany et al. paper reports approval by the ethics committee of the Charité – Universitätsmedizin Berlin (EA1/077/18); this verified statement is recorded in `dataset_description.json`.

## Directory layout

The repository contains one root-level README file named `README` (there is no `README.md`), the root metadata files `dataset_description.json`, `participants.tsv`, `participants.json`, `CHANGES`, and `LICENSE`, and one directory for each of the 19 listed subjects. Each subject directory contains `ses-control/meg/` and `ses-exp/meg/`. Each session `meg/` directory contains two recordings (`acq-nostim` and `acq-stim`), and for each recording its `.fif`, `*_meg.json`, `*_events.tsv`, and `*_events.json` files; each session also contains one `*_coordsystem.json`. There is no derivatives directory, processing scripts directory, or sourcedata directory.
