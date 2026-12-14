[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001069-blue)](https://doi.org/10.82901/nemar.nm001069)

# Frustration and interpersonal competition study: single-column HbO fNIRS of competing dyads

## What this dataset is

BIDS (derivative) fNIRS dataset. The title follows the name under which the associated paper cites this data (Liu, J. Dataset from: "Frustration and interpersonal competition study", reference 83 of the paper below, cited from its Data availability statement), narrowed to what is deposited: one HbO time-series column per participant from fNIRS hyperscanning of dyads during a competition task. The ScienceDB record itself is titled only "subject". This deposit contains 140 participant(s); 140 SNIRF recording(s); task(s): competition. Source record: https://doi.org/10.57760/sciencedb.15908.
Associated study: "Frustration reduces interpersonal competition through dynamic interpersonal neural synchronization in dyads" (https://doi.org/10.1038/s42003-026-10573-6).
Source: doi:10.57760/sciencedb.15908 (ScienceDB record title: "subject"; CC-BY-NC-4.0). Authors as listed by the source: JingYue.

fNIRS hyperscanning of same-gender stranger dyads (Shimadzu LIGHTNIRS, 22 prefrontal channels per participant, 13.3 Hz) during a keypress competition task after a frustration (FC) or control (CC) task. The paper's data availability statement cites this ScienceDB record.

This BIDS-NIRS conversion holds 140 recording(s) from 140 participant label(s). Dataset type: derivative.

## What the data are
- One recording per participant: 70 CC files and 70 FC files (35 dyads per condition x 2 members), matching the paper's final sample.
- Each upstream file holds one HbO column only (n x 1), not the 22 recording channels described in the paper.
- participants.tsv: condition = upstream folder (CC = control condition, FC = frustration condition, as defined in the paper); dyad = folder + file stem; dyad_member = a/b suffix.

## Conversion
- MATLAB .mat columns converted to SNIRF; values unchanged.
- Upstream MATLAB analysis scripts (competition/code) are not included; see the source record.

## Not stated by the source (left n/a, NaN or nominal)
- Which recording channel the single HbO column is.
- The unit of the HbO values (no dataUnit written).
- Task timing / event markers (no events written).
- Optode positions (NaN); channel written as nominal S1_D1.
- Leader/follower roles, age and sex per participant.

## Reading the files
The SNIRF v1.0 HDF5 files can be read directly with `h5py` or the Python `snirf` package (`nirs/data1/dataTimeSeries` and `nirs/data1/time`, single `hbo` channel at 13.3 Hz). Note that `mne.io.read_raw_snirf` requires at least two chromophores (HbO and HbR) and raises a `ValueError` on single-chromophore HbO-only SNIRF files.

## Ethics
Ethics statement, verbatim from Liu et al. (2026) Communications Biology, doi:10.1038/s42003-026-10573-6 (PMC13677735), Methods, Participants; the paper's Data availability statement cites doi:10.57760/sciencedb.15908:

> Written informed consent was obtained from all participants prior to the experiment. The study protocol was approved by the Medical Ethics Committee of North China University of Science and Technology (No. 2023030). All ethical regulations relevant to human research participants were followed.

## Citation and contact

JingYue. "subject" (upstream ScienceDB record title). https://doi.org/10.57760/sciencedb.15908 (CC-BY-NC-4.0). This deposit is a BIDS conversion (sample values unchanged) of that release.

## Licence and ethics status (2026-12-11)

- Licence recorded for this deposit: CC-BY-NC-4.0 (matches the source Science Data Bank record https://doi.org/10.57760/sciencedb.15908, released under Creative Commons Attribution Non Commercial 4.0 International).
- Ethics approvals recorded in dataset_description.json: Written informed consent was obtained from all participants prior to the experiment. The study protocol was approved by the Medical Ethics Committee of North China University of Science and Technology (No. 2023030). All ethical regulations relevant to human research participants were followed.

## At a glance

- 140 participant(s); 140 SNIRF recording(s); task(s): competition; device (sidecar): Shimadzu; sampling 13.3 Hz (sample values unchanged from upstream .mat columns; details in Conversion above).
