[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001193-blue)](https://doi.org/10.82901/nemar.nm001193)

# EEG data for observing the video stimuli

## Overview

This BIDS EEG dataset contains 34 continuous EDF recordings (12.2 hours in total) from 17 healthy adults (`sub-01` to `sub-17`). Each participant has two sessions (`ses-1`, `ses-2`) of the same video observing task (`task-videoobserving`), with one recording per session. It was converted from version 1 of the Mendeley Data record listed under Source.

The data were collected in autumn 2018 at the MIPT Neurorobotics Lab (Dolgoprudny, Moscow Region) for the study *Natural image reconstruction from brain waves: a novel visual BCI system with native feedback* (Rashkov et al., 2019). Participants watched a video made of 117 short clips from five categories, separated by black-screen pauses of 2-3 s.

## Recording setup

- **Equipment**: 128-channel MCS EEG cap and NVX-136 amplifier (Medical Computer Systems Ltd.), recorded with NeoRec software.
- **Sampling rate**: 500 Hz.
- **Filters**: the EDF headers of the deposited files list a 0.5 Hz high-pass, a 50 Hz low-pass and a 50 Hz notch filter.
- **Channels**: 131 per recording: 128 scalp EEG channels referenced to the ears (`A1`, `A2`, or both, as given in each channel name) and three additional inputs, `Diff 2`, `Diff 3` and `Diff 4`, typed `MISC`. Upstream does not say what the three inputs measured, and they are flat in many recordings.
- **Reference caution**: upstream marks `sub-06`, `sub-07`, `sub-10`, `sub-12`, `sub-13` and `sub-17` as "Re-referencing required" because their ear signals were inconsistent. The signals here are as deposited and have not been re-referenced.
- **Bad channels**: `status` in each `*_channels.tsv` is `bad` for channels named in the upstream bad-channel list of that participant. The list is per participant, so it is applied to both sessions.
- **Bad segment**: upstream notes bad data from 20 to 70 s in `sub-15`, `ses-1`, before the first clip.

## Events

Each recording has an `*_events.tsv` with 117 clips (3978 in total), taken from the upstream annotation tables. `onset` and `duration` are in seconds, and `exemplar` is the index of the clip within its category.

| `trial_type` | Clips per recording | Category |
|---|---|---|
| `abstract` | 17 | Abstract forms |
| `waterfall` | 25 | Waterfalls |
| `face` | 25 | Faces |
| `mechanism` | 25 | Goldberg mechanisms |
| `speed` | 25 | Speed |

## Conversion

- The EEG samples are those of the deposited EDF files. The patient, recording and date fields of the EDF headers were anonymized.
- Not included: the upstream ICA matrices and topographies, the table of sensor positions and the clip screenshots. They remain in the Mendeley Data record. The video itself was not released by the authors for copyright reasons.
- `derivatives/neuralreport/` holds an automated signal quality summary.

## Source

- **Dataset**: Bobe A., Fastovets D., Komarova M., Rashkov G., Alekseev A. (2019). *EEG data for observing the video stimuli*. Mendeley Data, V1. https://doi.org/10.17632/s2dxrv45fr.1 (https://data.mendeley.com/datasets/s2dxrv45fr/1)
- **Preprint**: Rashkov G., Bobe A., Fastovets D., Komarova M. (2019). *Natural image reconstruction from brain waves: a novel visual BCI system with native feedback*. bioRxiv. https://doi.org/10.1101/787101

## License

CC-BY-4.0, as in the source record. The full text is in `LICENSE`.

## Ethics

From the *Subjects* section of the preprint: "The human protocol was approved by the local Institutional Ethical Committee (#5 of 18.05.2018)." The same section states: "The subjects were informed about the experimental protocol and signed the informed consent form."
