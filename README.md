[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001752-blue)](https://doi.org/10.82901/nemar.nm001752)

# HuangheZhang/UpperMyo (Zhang et al., 2026)

UpperMyo is a six-channel upper-limb surface electromyography (sEMG) dataset containing 264 recordings from 24 participants, covering eight upper-limb actions.

This BIDS dataset contains 264 recordings from 24 participants (sub-01 to sub-24), 1.47 hours of data in total (measured from the BIDS BDF headers; sampling rate 1000 Hz).

## Source
Upstream record: HuangheZhang/UpperMyo, commit 841e8f6df7fe50ba6ac04a102943a4cd6fea845d, https://github.com/HuangheZhang/UpperMyo/tree/841e8f6df7fe50ba6ac04a102943a4cd6fea845d (CC-BY-4.0), retrieved 2026-12-15. Versioned SourceDatasets entry matches dataset_description.json and CHANGES.

## Dataset description
- Participants: 24 (subject_1 to subject_24 mapped to sub-01 to sub-24)
- Recordings: 264 valid_data_output.csv files (one per subject_*/data* folder). Each file contains 20 seconds of sEMG (five 4-second action segments, separated by !!! markers in the source that were removed for BIDS conversion; only action samples retained).
- Actions (label codes):
  - zq = Hand opening (HO)
  - zqq = Elbow flexion (EF)
  - zsz = Elbow extension (EE)
  - wsz = Wrist extension (WE)
  - wns = Wrist ulnar deviation (UD)
  - wwz = Wrist radial deviation (RD)
  - wq = Hand closing (HC)
  - wqq = Wrist flexion (WF)
  - none = Background (present only in all_data_output.csv which was excluded to avoid duplicate signals)
- Channels (6): channel1=BB biceps brachii, channel2=TB triceps brachii, channel3=ECR extensor carpi radialis, channel4=ECU extensor carpi ulnaris, channel5=FCR flexor carpi radialis, channel6=FCU flexor carpi ulnaris. Units microvolts (uV). Sampling rate 1000 Hz.
- Conversion: CSV time-series decoded using column headers and documented sampling rate/unit, written as 24-bit BDF with physical range covering data, round-trip verified, no filtering/resampling/re-referencing. Events: label column value changes kept as file gives them.

## What was converted
- All valid_data_output.csv files (264) as EMG BDF recordings with `*_channels.tsv`, `*_emg.json`, `*_events.tsv`, and `*_events.json` in `sub-*/emg/`, plus per-subject `sub-*_scans.tsv` at each subject root.
- Subject, task labels from upstream folder names (task names sanitized: data1validdataoutput etc).

## What was left out
- all_data_output.csv files (70-second complete recordings) left out because action signals in paired full and valid CSVs are identical and must not be treated as independent recordings. 264 all_data files excluded.
- PNG figures (complete_data.png, data*.png) left out - native images the identifier screen cannot fully clear.
- No demographics beyond subject labels: participants.tsv lists subject labels only.

## Ethics
The study was conducted in accordance with the Declaration of Helsinki and approved by the Institutional Review Board of Shandong University (approval number: IRB-SBMS-SDU(L)2025-01-3), with informed consent obtained from all participants (Li et al., 2026, Technologies, https://doi.org/10.3390/technologies14120779).

## License
CC-BY-4.0, see LICENSE file (official CC-BY-4.0 legal code).

## File Layout

- `dataset_description.json`, `participants.tsv`, `participants.json`, `CHANGES`, `README.md`, `LICENSE`: BIDS root metadata and official CC-BY-4.0 license text.
- `sub-01/sub-01_scans.tsv`..`sub-24/sub-24_scans.tsv`: Per-subject scan inventories at each subject root directory.
- `sub-01/emg/`..`sub-24/emg/`: 264 BDF surface EMG recordings (`*_emg.bdf`, `*_emg.json`, `*_channels.tsv`, `*_events.tsv`, `*_events.json`).
- `derivatives/neuralreport/`: Quality-control report (`report.html`, `summary.json`, `dataset_description.json`, `README.md`).
