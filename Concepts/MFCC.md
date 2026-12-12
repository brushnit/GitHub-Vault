---
type: concept
aliases:
  - Mel-frequency cepstral coefficients
tags:
  - concept
  - audio
  - features
---
# MFCC

> [!note] General background
> This definition is general background. It is not taken from the project source.

MFCC means mel-frequency cepstral coefficients. They describe the shape of a sound spectrum on the mel scale, which follows human hearing. Audio tools compute them per short frame. Many systems summarize them with statistics such as the mean and the variance.

## Used in

- [[side-channel]]: `audio.ipynb` uses 13 coefficients per 90 ms segment. The feature vector has 42 values: mean (13), standard deviation (13), mean delta (13) and 3 spectral values (centroid, bandwidth, rolloff).
- [[side-channel]]: `sidechannel.ipynb` uses 128 coefficients with FFT 4096, hop 512 and 128 mels. The feature vector has 902 values. It holds mean, variance, max, min and median (5 x 128 = 640), 6 spectral values, and mean delta and mean delta-delta (2 x 128 = 256).
