[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001317-blue)](https://doi.org/10.82901/nemar.nm001317)

# sourcedata (raw EEG files) from the study "effects of TBS of the DLPFC with TMS-EEG"

Source repository: https://doi.org/10.25452/figshare.plus.19294641.v2 (DOI: 10.25452/figshare.plus.19294641.v2). Licence: CC0-1.0.
Associated publication: Nikolin et al. (2022), Scientific Data, DOI: 10.1038/s41597-022-01820-6 (PMC9681877).

This derivative BIDS EEG dataset contains continuous 2048 Hz TMSi Refa recordings (64 EEG channels in 10-20 EasyCap layout grounded at Fpz with common-average reference, 1 ECG channel, and 2 EOG channels `EOG_VERT` and `EOG_LAT`) from 24 healthy adult participants (127.0102 hours total across up to 5 crossover sessions of iTBS, cTBS, and sham TBS applied to left DLPFC).

## Scope & Provenance
Converted all raw FieldTrip `.mat` session recordings (`sub-*_ses-*_sourcedata.mat`) from Figshare+ `19294641` (`v2`) into BIDS BrainVision (`IEEE_FLOAT_32`) with all calendar dates/times (`s*_date_time`, `hdr.measurementdate`, `hdr.measurementtime`, `hdr.path`, `hdr.filename`) stripped. Upstream missing sessions (`sub-08` session 5 in `sub-08_miss_S5.7z`, `sub-15` session 3 per `participants.csv`, and `sub-17` session 2 in `sub-17_miss_S2.7z`) are absent upstream. MRI/DTI scans (`figshare:19306594`), MATLAB analysis code (`figshare:17283917`), and pre-epoched block files (`figshare:19297701`) remain at the upstream Figshare+ collection (`c.5910329`).

## Authors Note
`Authors` in `dataset_description.json` matches the 3 creators on the Figshare+ DataCite record (`10.25452/figshare.plus.19294641.v2`). Upstream `dataset_description.csv` and the Scientific Data paper (`10.1038/s41597-022-01820-6`) also credit Ashley Wang, Donel Martin, and Colleen Loo.

## Ethics
Written informed consent was obtained from all participants prior to starting the study, which was approved by the University of New South Wales Human Research Ethics Committee (HC17765).

## Session Completeness Note

Across 24 participants x 5 sessions (120 planned), 116 sessions are present: 4 sessions are absent or truncated upstream (`sub-08` `ses-05`, `sub-10` `ses-05`, `sub-15` `ses-03`, and `sub-17` `ses-02`, reconciling the paper's note of 1 session excluded due to technical issues alongside 3 missing/truncated upstream session archives).

## Derivatives

Light QC summary metrics (`report.html`, `summary.json`, `details.tsv`, `README.md`) are stored in `derivatives/neuralreport/`.
