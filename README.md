# Estimation of Emotional Arousal Changes of a Group of Individuals during Movie Screening Using Steady-State Visual-Evoked Potential

This dataset is a BIDS conversion of [10.6084/m9.figshare.15067200.v1](https://doi.org/10.6084/m9.figshare.15067200.v1), associated with Park et al. (2021), *Frontiers in Neuroinformatics* 15:731236 ([10.3389/fninf.2021.731236](https://doi.org/10.3389/fninf.2021.731236)).

- Original title: Estimation of Emotional Arousal Changes of a Group of Individuals during Movie Screening Using Steady-State Visual-Evoked Potential
- Source DOI: `https://doi.org/10.6084/m9.figshare.15067200.v1`
- Associated paper: `https://doi.org/10.3389/fninf.2021.731236`
- License: `CC-BY-4.0` (see `LICENSE`)
- Version: `1.0.2`

## BIDS Conversion

- Task: `ssvep`, Modality: `eeg` (`DatasetType: raw`)
- Subjects: `1` (`sub-01`), Sessions: `0`, Recordings: `1` (`sub-01/eeg/sub-01_task-ssvep_eeg.vhdr`, BrainVision format exported with `pybv 0.8.1` / `MNE`)
- Channel counts & sampling rate: `11` EEG channels (`E01`–`E11`, `µV`; `EEGChannelCount: 11`, `EOGChannelCount: 0`, `ECGChannelCount: 0`, `EMGChannelCount: 0`, `MiscChannelCount: 0`, `TriggerChannelCount: 0`) sampled at `250.0 Hz` (`RecordingType: continuous`, `0.9387 h` duration, `PowerLineFrequency: 50 Hz`, `EEGReference: n/a`).
- Upstream Figshare release files: `10.6084/m9.figshare.15067200.v1` distributes `Data.mat` (`Fear` 275 s and `Nervous` 270 s EEG arrays at `512 Hz` across 11 channels `Fp1, Fp2, F3, Fz, F4, PO3, POz, PO4, O1, Oz, O2` for 6 participants), `Questionnaire.mat` (survey responses from 37 viewers), and `Data_Description.docx`. Those upstream files (`Data.mat`, `Questionnaire.mat`, `Data_Description.docx`) are not included in this BIDS tree; the converted `sub-01` BrainVision recording uses generic `E01`–`E11` channel names at `250.0 Hz` (`0.9387 h`), and `sub-01_task-ssvep_eeg.vmrk` retains `DataFile=sub-01_task-rest_eeg.eeg` from before the task label was corrected to `ssvep`.

## Task Description

Steady-state visual evoked potential (SSVEP) paradigm during movie screening (Park et al., 2021). Participants watched two emotionally arousing video clips (*Ju-on 2*, 2003, 275 s for fear; and *Bang! You're Dead*, 1985, 270 s for nervousness) superimposed on a background video of six alternating scattered colored-dot patterns presented at 6 frames/s (`6 Hz` SSVEP visual stimulus) so that emotional arousal modulated the continuous SSVEP EEG response. This BIDS deposit converts the continuous EEG recording (`sub-01/eeg/sub-01_task-ssvep_eeg.vhdr`) representing `sub-01`.

## Study Scope

Although the upstream study and title (*"...of a Group of Individuals..."*) enrolled 6 healthy male EEG participants (`Data.mat`) and 37 behavioral movie viewers (`Questionnaire.mat`), this BIDS deposit contains only a single continuous BrainVision EEG recording (`1` subject, `sub-01`) rather than the full 6-participant cohort or the questionnaire survey data.

## Ethics

All experimental protocols were approved by the institutional review board of Hanyang University (IRB No. HYI-14-167-11) according to the Declaration of Helsinki.

Written informed consent was obtained from participants in the original study (Park et al., 2021); no new human-subjects data were collected for this BIDS conversion.

## Directory layout

- `dataset_description.json`: BIDS dataset metadata (`Version: 1.0.2`, `License: CC-BY-4.0`)
- `CHANGES`: release history
- `LICENSE`: official `CC-BY-4.0` license text
- `README.md`: dataset documentation
- `participants.tsv`, `participants.json`: participant table (`1` participant, `sub-01`) and column definitions
- `sub-01/eeg/sub-01_task-ssvep_channels.tsv`: channel table (`11` EEG channels `E01`–`E11`, `µV`)
- `sub-01/eeg/sub-01_task-ssvep_eeg.json`: BIDS EEG sidecar metadata (`TaskName: ssvep`, `SamplingFrequency: 250.0`)
- `sub-01/eeg/sub-01_task-ssvep_eeg.vhdr`, `sub-01_task-ssvep_eeg.vmrk`, `sub-01_task-ssvep_eeg.eeg`: BrainVision EEG recording (`0.9387 h`)
- `derivatives/neuralreport/README.md`, `dataset_description.json`, `report.html`, `summary.json`: automated QC report (`1` subject, `1` recording, `11` channels, `250.0 Hz`)
