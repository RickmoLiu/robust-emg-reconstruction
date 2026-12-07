# Selected audio examples

FULL is synthesized speech from all eight EMG channels, not a human reference recording. DIRECT uses missing-channel input without reconstruction; TCN reconstructs those same channels.

Selected post-hoc illustrations, not representative aggregate results. For each sample and K, select the missing-channel configuration minimizing the larger of Whisper and DeepSpeech utterance WER; break ties by their mean, then configuration index. Configurations need not be nested. DIRECT and TCN always use the same missing channels. Cached formal scores are reused; audio is unchanged. WER is not a perceptual quality rating.

Download this folder (or the repository ZIP) and open **index.html** for the tabbed player. GitHub displays HTML source rather than hosting this page. The links below open the individual WAV files. No audio autoplays.

## Sample E

> The light upon the railway puzzled me at first; there were a black heap and a vivid glare, and to the right of that a row of yellow oblongs.

[FULL — all 8 channels](audio/E/full.wav) · 10.6 s · Whisper 10.34% · DeepSpeech 13.79%

| K | Missing channels | DIRECT audio | TCN audio | TCN WER: Whisper / DeepSpeech |
|---|---|---|---|---|
| K1 | CH2 | [Listen](audio/E/k1-direct.wav) | [Listen](audio/E/k1-tcn.wav) | 17.24% / 13.79% |
| K2 | CH2-CH5 | [Listen](audio/E/k2-direct.wav) | [Listen](audio/E/k2-tcn.wav) | 24.14% / 20.69% |
| K3 | CH2-CH6-CH8 | [Listen](audio/E/k3-direct.wav) | [Listen](audio/E/k3-tcn.wav) | 24.14% / 24.14% |
| K4 | CH2-CH6-CH7-CH8 | [Listen](audio/E/k4-direct.wav) | [Listen](audio/E/k4-tcn.wav) | 31.03% / 34.48% |

## Sample F

> The soldiers were having the greatest difficulty in making them realise the gravity of their position.

[FULL — all 8 channels](audio/F/full.wav) · 5.9 s · Whisper 0.00% · DeepSpeech 18.75%

| K | Missing channels | DIRECT audio | TCN audio | TCN WER: Whisper / DeepSpeech |
|---|---|---|---|---|
| K1 | CH4 | [Listen](audio/F/k1-direct.wav) | [Listen](audio/F/k1-tcn.wav) | 0.00% / 6.25% |
| K2 | CH5-CH8 | [Listen](audio/F/k2-direct.wav) | [Listen](audio/F/k2-tcn.wav) | 0.00% / 6.25% |
| K3 | CH4-CH6-CH8 | [Listen](audio/F/k3-direct.wav) | [Listen](audio/F/k3-tcn.wav) | 12.50% / 25.00% |
| K4 | CH2-CH5-CH6-CH8 | [Listen](audio/F/k4-direct.wav) | [Listen](audio/F/k4-tcn.wav) | 18.75% / 37.50% |

## Sample G

> After a while I left them, and went on to the railway station to get as many morning papers as I could.

[FULL — all 8 channels](audio/G/full.wav) · 7.0 s · Whisper 0.00% · DeepSpeech 13.64%

| K | Missing channels | DIRECT audio | TCN audio | TCN WER: Whisper / DeepSpeech |
|---|---|---|---|---|
| K1 | CH6 | [Listen](audio/G/k1-direct.wav) | [Listen](audio/G/k1-tcn.wav) | 0.00% / 9.09% |
| K2 | CH6-CH8 | [Listen](audio/G/k2-direct.wav) | [Listen](audio/G/k2-tcn.wav) | 0.00% / 13.64% |
| K3 | CH4-CH6-CH8 | [Listen](audio/G/k3-direct.wav) | [Listen](audio/G/k3-tcn.wav) | 22.73% / 27.27% |
| K4 | CH4-CH6-CH7-CH8 | [Listen](audio/G/k4-direct.wav) | [Listen](audio/G/k4-tcn.wav) | 9.09% / 40.91% |
