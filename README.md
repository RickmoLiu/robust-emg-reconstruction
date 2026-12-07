# Robust Reconstruction of Missing EMG Channels for Silent Speech Interfaces

**Independent Research Project | October 2026 – Present**

![Status](https://img.shields.io/badge/Status-Ongoing%20Research-477b9e) ![Release](https://img.shields.io/badge/Release-Research%20Preview-687483) ![Domain](https://img.shields.io/badge/Domain-Silent%20Speech-27866f)

Recovering missing facial EMG channels and investigating whether reconstructed signals preserve information for downstream speech recognition.

> **Research preview.** Ongoing, unpublished research. This repository presents selected experimental results, not a complete implementation or reproducibility release.

## Key Findings

- Evaluated all **162 missing-channel configurations** involving one to four missing channels in eight-channel facial sEMG.
- Conducted **seven leave-one-session-out folds**, comprising **1,588 held-out recording evaluations** on the single-speaker Gaddy & Klein dataset.
- Achieved mean missing-channel Pearson correlations of **0.714–0.800**, outperforming linear and ridge baselines at all four dropout levels.
- Reduced mean downstream DeepSpeech WER by **14.39–25.99 percentage points** relative to zero-filled inputs across the four dropout levels.
- Achieved lower DeepSpeech WER than both zero-filling and ridge reconstruction in **162/162 configurations** under the frozen downstream evaluation protocol.

These preliminary findings are specific to the evaluated single-speaker setting; they do not establish cross-speaker generalization or statistical significance.

[Overview](#overview) · [Experimental scope](#experimental-scope) · [Reconstruction results](#signal-reconstruction-on-gaddy-data) · [Downstream evaluation](#downstream-speech-recognition) · [Limitations](#interpretation-and-limitations) · [Availability](#availability)

<p align="center">
  <img src="assets/reconstruction-overview.png" width="850" alt="Conceptual missing-channel reconstruction: observed channels in blue, missing channels reconstructed in green">
</p>

*Conceptual illustration using synthetic signals. The traces are neither participant data nor experimental model predictions. Observed channels are preserved; only missing channels are reconstructed.*

## Overview

Silent speech interfaces use muscle activity to capture speech-related information without requiring audible speech. Losing an electrode removes an entire input channel. This project investigates how much of that signal—and its downstream utility—can be recovered from the channels that remain.

The study compares a mask-aware temporal convolutional reconstruction model with linear and ridge-regression baselines. It evaluates both waveform fidelity and speech recognition after a frozen EMG-to-speech pipeline. A high waveform correlation alone does not establish intelligibility.

## Experimental scope

| Setting | Evaluation scope |
|---|---|
| Input | Eight facial sEMG channels; complete-channel loss throughout each recording |
| Dropout configurations | All 162 subsets of one to four missing channels (8 / 28 / 56 / 70) |
| Reconstruction data | Gaddy & Klein: one speaker, seven recording sessions |
| Reconstruction evaluation | 1,588 held-out recording evaluations across seven leave-one-session-out folds |
| Downstream evaluation | 99-recording intersection with the official Gaddy test split; each recording is held out from its corresponding reconstruction fold |
| Protocol | Training-derived normalization, validation-based selection, frozen downstream models during reconstruction evaluation |

## Signal reconstruction on Gaddy data

Pearson correlation is higher-is-better; normalized RMSE (NRMSE) is lower-is-better. Only missing channels are scored.

<p align="center">
  <img src="assets/reconstruction-pearson.png" width="850" alt="Grouped bars comparing Linear, Ridge and TCN Pearson correlation across one to four missing channels">
</p>

*Figure 1. Mean missing-channel Pearson correlation across dropout levels. Bars show the reported macro averages, not uncertainty intervals.*

| Missing channels | Configurations | Linear Pearson ↑ | Ridge Pearson ↑ | TCN Pearson ↑ | TCN NRMSE ↓ |
|---|---:|---:|---:|---:|---:|
| 1 | 8 | 0.5993 | 0.6519 | **0.8004** | 0.5907 |
| 2 | 28 | 0.5754 | 0.6251 | **0.7799** | 0.6166 |
| 3 | 56 | 0.5454 | 0.5911 | **0.7524** | 0.6488 |
| 4 | 70 | 0.5084 | 0.5475 | **0.7136** | 0.6895 |

*Linear uses the best available single-channel regression baseline. Results average missing targets within each recording/configuration, then recordings within sessions, configurations within each dropout level, and sessions with equal weight. These are macro averages, not per-recording guarantees or confidence intervals.*

## Downstream speech recognition

The evaluation follows **EMG → frozen Gaddy synthesis model → HiFi-GAN audio → ASR → WER**. No downstream model is retrained for a missing-channel condition.

- **FULL:** original eight-channel input.
- **DIRECT:** missing channels zero-filled without reconstruction.
- **RIDGE / TCN:** only missing channels replaced by reconstructed signals.

For each configuration, WER is computed over the same 99 recordings. Each row below is the equal-weight mean of configuration-level corpus WERs, not the mean of utterance WERs. WER values are percentages; reductions are **percentage points (pp)**.

### Gaddy / DeepSpeech evaluation

The reproduced FULL baseline is **36.0294% WER** (588 edits / 1,632 reference words), consistent with the original project's approximately 36% synthesis-WER reference. This baseline is a reproduction of the pretrained stack, not a new model contribution.

<p align="center">
  <img src="assets/deepspeech-wer.png" width="850" alt="Grouped WER bars for Direct, Ridge and TCN with the full-channel baseline at 36.03 percent">
</p>

*Figure 2. Mean DeepSpeech WER across dropout levels. The dashed line marks the reproduced FULL baseline; lower is better.*

| Missing channels | DIRECT WER ↓ | Ridge WER ↓ | TCN WER ↓ | DIRECT − TCN (pp) ↑ |
|---|---:|---:|---:|---:|
| 1 | 60.08 | 53.66 | **45.69** | 14.39 |
| 2 | 84.27 | 75.24 | **58.28** | 25.99 |
| 3 | 94.43 | 88.71 | **72.22** | 22.21 |
| 4 | 98.53 | 94.70 | **83.66** | 14.87 |

TCN reconstruction yields lower WER than both DIRECT and Ridge in **162/162 configurations** under this evaluation. The primary metric retains all 99 recordings, including the reference that becomes empty under the official text transformations, and uses the official full-list corpus aggregation.

### Whisper-medium evaluation

A separate formal evaluation uses frozen **Whisper-medium**, peak-normalized synthesized audio, and June-compatible text processing. Its FULL baseline is **24.8632% WER**. This table uses the original formal decoding results; no post-hoc anti-repetition decoding results are substituted.

<p align="center">
  <img src="assets/whisper-wer.png" width="850" alt="Direct and TCN Whisper-medium WER across four dropout levels, with full-channel baseline at 24.86 percent">
</p>

*Figure 3. Mean Whisper-medium WER under its separate evaluation protocol. Values above 100% are retained. The dashed line marks the FULL baseline.*

| Missing channels | DIRECT WER ↓ | TCN WER ↓ | DIRECT − TCN (pp) ↑ | Configurations with TCN &lt; DIRECT |
|---|---:|---:|---:|---:|
| 1 | 53.52 | **35.63** | 17.89 | 8/8 |
| 2 | 98.83 | **52.35** | 46.48 | 28/28 |
| 3 | 122.60 | **71.44** | 51.16 | 56/56 |
| 4 | 110.59 | **100.23** | 10.36 | 48/70 |

At four missing channels, TCN wins in **48 configurations**, ties in **1**, and loses in **21**. This is a substantial remaining limitation, despite the lower average WER. WER can exceed 100% because insertions are counted; values are not capped.

The Whisper protocol pools per-utterance word-edit counts using its guarded reference denominator. Its normalization and scoring differ from the DeepSpeech evaluation, so absolute scores across the two ASR systems are not a controlled comparison of reconstruction quality. The frozen synthesis stack uses the official Gaddy assets; the Whisper evaluation should not be read as an exact reproduction of every detail of another paper's protocol.

## Interpretation and limitations

The results support studying reconstruction as a way to reduce the downstream impact of missing electrodes within the evaluated setting. They do not establish clinical utility, cross-speaker generalization, or statistical significance.

- Both signal and downstream studies use a single speaker; seven sessions are not seven participants.
- The 1,588-recording signal cohort and 99-recording downstream cohort are distinct evaluation scopes.
- Fold-local training/validation/test isolation does not erase historical development exposure. Some Gaddy evaluation data had been encountered in earlier development; this is not presented as a pristine, researcher-unseen benchmark.
- Reconstruction remains imperfect, and downstream degradation is severe at higher dropout levels, particularly in the formal Whisper K4 results.

## Ongoing work

External validation on **EMG-VCTK**, introduced with *DiffMV-ETS*, is in progress. That research line is not yet complete and its performance results are not presented here.

## Research topics

Biosignal reconstruction · Missing modalities · Temporal modeling · Silent speech interfaces · Session-aware evaluation · Downstream robustness

## Availability

This research preview contains selected aggregate results, visualizations of those results and an original synthetic illustration. Core model implementations, architecture specifications, training procedures, checkpoints, participant signals, full experiment logs and internal research materials are not released. The experiments cannot be reproduced from this repository alone. No submission, acceptance or publication is claimed.

Datasets must be obtained from their original providers under their respective terms. No project-wide software or data license is granted by this preview.

## References

- Gaddy, D. and Klein, D. **Digital Voicing of Silent Speech.** EMNLP 2020. [Paper](https://aclanthology.org/2020.emnlp-main.445/) · [Dataset](https://doi.org/10.5281/zenodo.4064408)
- Gaddy, D. and Klein, D. **An Improved Model for Voicing Silent Speech.** ACL 2021. [Paper](https://aclanthology.org/2021.acl-short.23/) · [Official project](https://github.com/dgaddy/silent_speech)
- Scheck, K. et al. **DiffMV-ETS: Diffusion-based Multi-Voice Electromyography-to-Speech Conversion using Speaker-Independent Speech Training Targets.** Interspeech 2025. [Paper](https://www.isca-archive.org/interspeech_2025/scheck25_interspeech.html) · [EMG-VCTK](https://osf.io/jbsu2/)
- Hwang et al. **EMG-to-Speech with Fewer Channels.** [Public evaluation code](https://github.com/SPJune/SS_by_Channel)

These references credit prior work and datasets; they are not publications of this independent project.

## Author

**Ruchen Liu** · Independent Researcher<br>
M.Sc. in Electrical Engineering and Information Technology, Leibniz University Hannover (2026)

[Google Scholar](https://scholar.google.com/citations?user=Tfw5qKgAAAAJ) · [GitHub](https://github.com/RickmoLiu) · [ORCID](https://orcid.org/0009-0005-0465-1729) · [LinkedIn](https://www.linkedin.com/in/ruchen-liu/)


## Selected audio examples

[Listen to samples E, F and G](audio-examples/README.md): full-channel synthesized speech and paired DIRECT / TCN examples for K1-K4. These are selected post-hoc illustrations, not replacements for the aggregate results above.
