[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001435-blue)](https://doi.org/10.82901/nemar.nm001435)

# Data from: Decoding intended speech with an intracortical brain-computer interface in a person with longstanding anarthria and locked-in syndrome

## Overview

Processed derivative intracortical electrophysiological (`ieeg`) BIDS conversion of binned spike-band power (`100 Hz`) recordings from one human BrainGate2 clinical trial participant (`sub-T17`) with longstanding anarthria and locked-in syndrome, converted from Dryad (`doi:10.5061/dryad.vq83bk481`, version `8`, `CC0-1.0`), Jude et al. (2026, *Cell Reports*, `doi:10.1016/j.celrep.2026.117162`, `PMC13335209`; preprint `doi:10.1101/2025.08.12.668516`).

Upstream Dryad `.mat` files store continuous block-level `binned_neural_spike_band_power` and `binned_neural_threshold_crossings` (`256` or `384` Utah-array channels across `6` or `4` arrays depending on active session array configuration) rather than raw 30 kHz broadband voltages. This NEMAR conversion packages **139 continuous BrainVision iEEG block recordings** totaling **20.3860 header-measured hours** across 14 session dates.

## Scope: Converted vs Omitted

- **Converted**: 139 valid continuous `binned_neural_spike_band_power` block recordings (20.3860 h at 100 Hz, 256, 384 channels `UTAH001`-`UTAH384`) under `sub-T17/ses-*/ieeg/`.
- **Omitted**: Secondary `binned_neural_threshold_crossings`, diagnostic `.png` plots (140 images), `.db` metadata, and online decoder logit/status fields remain at the pinned Dryad release (`doi:10.5061/dryad.vq83bk481`); 1 empty/truncated source `.mat` files skipped (20240523_184141_(7).mat (480186208B: ValueError)); 0 audio or video files exist in this release.

## Tasks and Labels

- Tasks derived from upstream `graph_name`: `task-braintotextclosedloop`, `task-braintotextopenloop`, `task-diagnostic`, `task-t17readingtask`.

## Ethics

> Permission for this study was granted by the U.S. Food and Drug Administration and the Institutional Review Boards of Massachusetts General Hospital, Brown University, and the VA Providence Healthcare System. Research sessions were conducted with participant T17 who is enrolled in the BrainGate2 clinical trial (ClinicalTrials.gov ID: NCT00912041).

Source: Jude et al. (2026), *Cell Reports*, `doi:10.1016/j.celrep.2026.117162` (`PMC13335209`).

## Limitations

- Signals are binned `binned_neural_spike_band_power` (`units = n/a`) at `100 Hz`. Upstream `.mat` blocks list trial `cue` arrays without explicit trial-onset bin indices, so `*_events.tsv` is omitted rather than fabricating trial timestamps. 3D electrode coordinates are not provided (`n/a`).

## At a glance

- 1 participant (`sub-T17`); 14 sessions; 139 continuous BrainVision iEEG recordings; 256, 384 channels at 100 Hz; 20.3860 h total.
