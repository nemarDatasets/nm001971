[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001971-blue)](https://doi.org/10.82901/nemar.nm001971)

# Estimation of Emotional Arousal Changes of a Group of Individuals during Movie Screening Using Steady-State Visual-Evoked Potential

This is a derivative EEG dataset: a BIDS conversion of signals that the source authors had already down-sampled (2048 Hz to 512 Hz) and re-referenced to Cz. It holds 11-channel EEG from six healthy adult men who watched two emotionally arousing movie clips over a flickering background that evoked a 6 Hz steady-state visual evoked potential (SSVEP).

## Source

- Dataset: Park, Kim, Han and Im (2021), figshare, version 1, https://doi.org/10.6084/m9.figshare.15067200.v1
- Paper: Park et al. (2021), *Frontiers in Neuroinformatics* 15:731236, https://doi.org/10.3389/fninf.2021.731236
- License: CC-BY-4.0 (see `LICENSE`)

## Paradigm

The task label `ssvep` denotes movie viewing with a flickering background. Participants sat 70 cm from a 24-inch LCD monitor. The background was a video of six images of scattered red/green dots shown at 6 frames per second. The movie clips were superimposed on it. After each clip, participants reported the two scenes that impressed them most.

| `trial_type` | Marker | Clip | Length |
|---|---|---|---|
| `fear` | 1 | edited from *Ju-on 2* (2003) | 275 s |
| `nervous` | 2 | edited from *Bang! You're Dead* (1985) | 270 s |

## Contents

- 6 participants (`sub-01` to `sub-06`), 1 task (`ssvep`), 6 recordings in BrainVision format, 545 s each.
- 11 EEG channels: Fp1, Fp2, F3, Fz, F4, PO3, POz, PO4, O1, Oz, O2.
- Sampling rate: 512 Hz as deposited; 2048 Hz at acquisition with a BioSemi ActiveTwo system.
- Reference after preprocessing: Cz. During acquisition, the BioSemi system used common mode sense (CMS) and driven right leg (DRL) electrodes.

Each recording joins two separate segments: `fear` (0 to 275 s) and `nervous` (275 to 545 s). The signal is not continuous across 275 s, where a New Segment marker is placed, so do not filter or epoch across that point. The segments follow the field order in `Data.mat` (`Fear`, then `Nervous`). The converter assigned marker codes 1 and 2 at the clip boundaries. The paper says the viewing order was randomized across participants, and the source does not give each participant's order.

## Scope

- Converted: all EEG in `Data.mat` (both clips, all six participants). The title says "a Group" because the study averages the SSVEP response over these six participants.
- Not converted: `Questionnaire.mat` (scene choices of 37 viewers) and `Data_Description.docx` (the data dictionary). The 37 viewers comprise the six EEG participants and 31 additional viewers who completed the survey without EEG recording.

## Notes on the signals

- Figshare does not specify the amplitude unit, so the channel tables list it as `n/a`. The BrainVision headers use µV as a storage convention. Each sample retains its source value rounded to float32, without rescaling. Treat absolute amplitudes as uncalibrated. Large DC offsets are present.
- The paper's methods describe O1, Oz and O2 only; the deposited file has all 11 channels listed above.
- The power-line frequency is 60 Hz, which is visible in the spectra.

## Ethics

All experimental protocols were approved by the institutional review board of Hanyang University (IRB No. HYI-14-167-11) according to the Declaration of Helsinki.

The paper also states: "Following a thorough explanation of the study protocol, all participants signed an informed consent form."

## Quality control

`derivatives/neuralreport/` holds an automated signal quality report.
